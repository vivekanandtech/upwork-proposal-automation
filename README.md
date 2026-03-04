# 🚀 Upwork Proposal Automation Workflow

> **Fully Automated End-to-End Upwork Job Detection & AI-Powered Proposal Generation**

An intelligent n8n workflow that autonomously monitors Upwork job listings, filters for skill matches, and generates personalized AI-driven proposals—delivered to Slack in real-time.

## 🎯 Overview

This workflow automates the entire Upwork freelancing intake pipeline:
- **Polls** Upwork job listings via RSS every minute
- **Filters** jobs based on skill matches (2+ skills required to proceed)
- **Validates** client quality (rating ≥ 4.5 or new clients)
- **Deduplicates** to prevent duplicate proposals
- **Generates** personalized proposals using GPT-4o-mini
- **Stores** everything in Airtable for tracking
- **Notifies** via Slack with full job details and AI-generated proposal

---

## 🔄 Workflow Architecture

### **Stage 1: Data Ingestion & Parsing**
```
RSS Feed Trigger → Parse Job Data
```
- **RSS Feed - n8n & Automation**: Polls Vollna RSS feed for job listings every 1 minute
- **Code in JavaScript**: Extracts and normalizes job data
  - Job title, description, budget, skills required
  - Client rating and total spent
  - Generates unique Job ID
  - Cleans up Upwork URLs

### **Stage 2: Intelligence Filtering**
```
Skills Match → Client Rating → Duplicate Check → Is New Job?
```
- **Filter: Skills Match**: 
  - Checks job title, description, and skills against your skill set
  - Requires **minimum 2 skill matches** to proceed
  - Adds `matchScore` and `matchedSkills` to the data flow
  
- **Filter: Client Rating**:
  - Accepts jobs from new clients (no rating history)
  - Accepts jobs from clients with ≥ 4.5 rating
  - Blocks low-quality clients (< 4.5 rating)

- **Airtable: Check Duplicate**:
  - Queries Airtable "Leads CRM" table by Job ID
  - Prevents duplicate proposals for the same job

- **Is New Job?**:
  - Conditional gate: Only proceeds if job is NOT already in Airtable

### **Stage 3: AI Generation & Notification**
```
Build OpenAI Payload → AI: Generate Proposal → Extract Text → Save to Airtable → Slack Notification
```
- **Build OpenAI Payload**: Constructs a comprehensive prompt including:
  - Full job details (title, description, requirements, budget)
  - Your professional profile with specific skills and experience
  - Instructions for personalization and positioning

- **AI: Generate Proposal** (GPT-4o-mini):
  - Generates a concise 150–250 word proposal
  - Direct, technical style (no fluff)
  - Opens with proof you read the exact job posting
  - Matches your skills to client requirements
  - Proposes a concrete first step or quick win
  - Ends with soft call-to-action

- **Extract Proposal Text**: Parses the OpenAI response

- **Airtable: Save Proposal**: Stores complete job + proposal data with fields:
  - Job Title, URL, Posted At, Budget
  - Skills Required, Matched Skills, Match Score
  - Client Rating, Total Spent
  - AI-Generated Proposal
  - Job ID (for deduplication)

- **Build Slack Message** & **Slack Notification**:
  - Formats a rich Slack notification with:
    - Job title and budget
    - Match score and matched skills
    - Job requirements and Posted date
    - Full job link
    - AI-generated proposal
    - Airtable record confirmation

---

## 📊 Core Nodes & Functions

| Node | Type | Purpose |
|------|------|---------|
| RSS Feed - n8n & Automation | Trigger | Polls RSS feed every 1 minute |
| Code in JavaScript | Code | Parses and normalizes job data |
| Filter: Skills Match | Code | Filters jobs by skill relevance |
| Filter: Client Rating | Code | Validates client quality |
| Airtable: Check Duplicate | Airtable | Queries existing jobs |
| Is New Job? | If/Else | Routes new jobs only |
| Build OpenAI Payload | Code | Constructs AI prompt with context |
| AI: Generate Proposal | LangChain (OpenAI) | Generates personalized proposal |
| Extract Proposal Text | Code | Parses AI response |
| Airtable: Save Proposal | Airtable | Stores job + proposal data |
| Build Slack Message | Code | Formats Slack notification |
| Slack Notification | Slack | Sends real-time alerts |

---

## 🛠️ Setup Instructions

### Prerequisites
- **n8n** instance (self-hosted or cloud)
- **OpenAI API** key (GPT-4o-mini access)
- **Airtable** account with:
  - Base named "Leads CRM"
  - Table with fields: Job Title, Job URL, Budget, Skills Required, Matched Skills, Match Score, Client Rating, Client Total Spent, AI Proposal, Job ID, etc.
- **Slack** workspace with bot access
- **Vollna RSS feed** URL for Upwork job listings

### Installation Steps

1. **Import the workflow** into your n8n instance:
   - Go to Workflows → Import
   - Upload `Upwork Proposal Automation.json`

2. **Configure Credentials**:
   - **OpenAI**: Add your OpenAI API key
   - **Airtable**: Add your Airtable Personal Access Token
   - **Slack**: Authenticate your Slack workspace

3. **Update Configuration**:
   - **RSS Feed URL**: Replace with your Vollna feed URL
   - **Airtable Base ID**: Update `appSiHdBYAYd3aE6c` with your base ID
   - **Airtable Table ID**: Update `tblsdovuW5uYeOPI7` with your table ID
   - **Slack Channel ID**: Update `C0AAQ577YRY` with your target channel
   - **Your Profile**: Edit the "Build OpenAI Payload" node to reflect your skills and experience

4. **Customize Skill Filters** (in "Filter: Skills Match" node):
   ```javascript
   const YOUR_SKILLS = [
     'n8n', 'automation', 'workflow', 'zapier', 'make.com', 'integromat',
     'email automation', 'ai', 'gpt', 'openai', 'claude', 'llm',
     'api integration', 'web scraping', 'python', 'javascript',
     'aws', 'bedrock', 'langchain', 'chatbot', 'data pipeline'
   ];
   ```
   Replace with your actual skill set.

5. **Customize Client Rating Threshold** (in "Filter: Client Rating" node):
   - Default: 4.5 stars
   - Modify the `ratingOk` condition as needed

6. **Activate the Workflow**:
   - Toggle "Active" to enable
   - Workflow will poll every 1 minute automatically

---

## 📈 Data Flow

```
RSS Job Feed (Every 1 min)
        ↓
   Parse Data
        ↓
   Skills Match? ─→ [NO] → Stop
        ↓ [YES]
   Client Rating ≥ 4.5? ─→ [NO] → Stop
        ↓ [YES]
   Already in DB? ─→ [YES] → Stop
        ↓ [NO]
   Generate AI Proposal
        ↓
   Save to Airtable
        ↓
   Send Slack Notification
        ↓
   [Complete]
```

---

## 🔐 Security Notes

- **Credentials are NOT stored** in the JSON export for GitHub
- Regenerate all credentials when importing:
  - OpenAI API key
  - Airtable token
  - Slack bot token
- Store IDs and secret tokens in n8n **Credentials** section, not in the workflow JSON
- Never commit credential values to version control

---

## ⚙️ Customization Guide

### Adjust Skill Matching Threshold
**File**: "Filter: Skills Match" node
- Change `if (matchScore < 2)` to `if (matchScore < 3)` for stricter filtering

### Modify Proposal Generation Style
**File**: "Build OpenAI Payload" node
- Update the system message to change AI tone/style
- Adjust `max_tokens` in parameters (currently 600)

### Add More Filters
Examples:
- **Budget minimum**: `if (job.budget < 1000) return []`
- **Budget maximum**: `if (job.budget > 50000) return []`
- **Posting time**: Filter for jobs posted in last 24 hours
- **Client history**: Check if client has completed jobs before

### Change Polling Frequency
**File**: "RSS Feed - n8n & Automation" node
- Default: 1 minute
- Options: "every X minutes/hours" in Trigger settings

---

## 📋 Airtable Schema

Expected table columns:
- **Job Title** (String)
- **Job URL** (String)
- **upwork_url** (String)
- **Posted At** (DateTime)
- **Budget** (String)
- **Skills Required** (String)
- **Matched Skills** (String)
- **Match Score** (Number)
- **Client Rating** (String)
- **Client Total Spent** (String)
- **AI Proposal** (Long Text)
- **Job ID** (String) - *Primary key for deduplication*
- **Status** (String) - *Optional: track proposal status*
- **Notes** (String) - *Optional: manual notes*

---

## 🚨 Troubleshooting

| Issue | Solution |
|-------|----------|
| No jobs detected | Check RSS feed URL is valid and returns results |
| Slack notifications not sending | Verify Slack bot has channel write permissions |
| Airtable save fails | Confirm field names match exactly (case-sensitive) |
| Proposals not generating | Check OpenAI API quota and rate limits |
| Duplicate jobs appearing | Ensure Job ID extraction is consistent |

---

## 📊 Performance Notes

- **Polling**: Runs every 1 minute (86,400 checks/day)
- **AI Cost**: ~$0.001 per proposal (GPT-4o-mini)
- **Airtable**: 1 query per job check, 1 create per new proposal
- **Slack**: 1 message per qualified job
- **Estimated Runtime**: ~30 seconds per workflow execution

---

## 🎓 Learning Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n RSS Feed Trigger](https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.rssfeedreadtrigger/)
- [n8n Airtable Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.airtable/)
- [OpenAI API Guide](https://platform.openai.com/docs)
- [Slack Bot Framework](https://api.slack.com/)

---

## 📄 License

This workflow is provided as-is for personal and commercial use.

---

## 💡 Tips & Best Practices

1. **Test Before Full Deploy**: Run a single job through manually first
2. **Monitor First Week**: Watch Slack channel to ensure accuracy of AI proposals
3. **Iterate Skill Filters**: Adjust based on jobs you're receiving
4. **Archive Old Records**: Periodically clean Airtable to maintain performance
5. **A/B Test Proposals**: Compare generated proposals with manual ones to refine prompts
6. **Set Budget Limits**: Add budget min/max filters to reduce noise
7. **Track Conversion**: Add a "Proposal Sent" → "Interview Booked" field to Airtable

---

**Built with ❤️ using n8n, OpenAI, Airtable & Slack**
