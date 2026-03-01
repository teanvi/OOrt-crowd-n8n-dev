# n8n Project — Claude Instructions

## Instance

- **URL**: https://primary-production-11433.up.railway.app
- **Hosted on**: Railway ("N8N (w/ workers)" template — Primary + Worker + Redis + Postgres)
- **Credentials**: stored in `.env` (N8N_API_KEY, N8N_ENDPOINT, N8N_MCP_ENDPOINT)

## Available MCP Tools

`list_workflows`, `get_workflow`, `create_workflow`, `update_workflow`, `delete_workflow`,
`activate_workflow`, `deactivate_workflow`, `execute_workflow`, `get_execution`,
`list_nodes`, `get_node_info`, `list_templates`

---

## CRITICAL: Webhook Node Creation Rules

**Every webhook node MUST include the `webhookId` field (UUID v4).**

Without `webhookId`, n8n cannot register the webhook in the database — the production URL will return 404 even if the workflow is active.

### Required webhook node template:

```json
{
  "id": "webhook-1",
  "name": "Webhook",
  "type": "n8n-nodes-base.webhook",
  "typeVersion": 2.1,
  "webhookId": "<generate-a-uuid-v4-here>",
  "parameters": {
    "httpMethod": "POST",
    "path": "my-path",
    "responseMode": "responseNode",
    "onError": "continueRegularOutput"
  }
}
```

Always generate a fresh UUID v4 for each webhook node. Never reuse UUIDs across workflows.

---

## Deploy Procedure for Webhook Workflows

After creating a webhook workflow via MCP:

1. Open the workflow in the n8n UI
2. Click **"Listen for test event"**, then send a test request to the test URL
3. Click **Publish**
4. Activate via API: `POST /api/v1/workflows/:id/activate`
5. Redeploy n8n so it picks up the new webhook on startup:
   ```
   railway redeploy --service Primary --yes
   ```

> **Why restart?** Post-startup API activation sets `active: true` in the DB but does NOT register the webhook in memory. A restart is required for newly activated workflows to register their webhooks.

---

## Common Workflow Templates

### Webhook → Code → Respond to Webhook

```json
{
  "nodes": [
    {
      "id": "webhook-1",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "webhookId": "<uuid-v4>",
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "my-endpoint",
        "responseMode": "responseNode",
        "onError": "continueRegularOutput"
      }
    },
    {
      "id": "code-1",
      "name": "Code",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [460, 300],
      "parameters": {
        "jsCode": "// Process incoming data\nreturn items;"
      }
    },
    {
      "id": "respond-1",
      "name": "Respond to Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [680, 300],
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ $json }}"
      }
    }
  ],
  "connections": {
    "Webhook": { "main": [[{ "node": "Code", "type": "main", "index": 0 }]] },
    "Code": { "main": [[{ "node": "Respond to Webhook", "type": "main", "index": 0 }]] }
  }
}
```

### Schedule → HTTP Request

```json
{
  "nodes": [
    {
      "id": "schedule-1",
      "name": "Schedule Trigger",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.2,
      "position": [240, 300],
      "parameters": {
        "rule": { "interval": [{ "field": "hours", "hoursInterval": 1 }] }
      }
    },
    {
      "id": "http-1",
      "name": "HTTP Request",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [460, 300],
      "parameters": {
        "method": "GET",
        "url": "https://example.com/api/data"
      }
    }
  ],
  "connections": {
    "Schedule Trigger": { "main": [[{ "node": "HTTP Request", "type": "main", "index": 0 }]] }
  }
}
```

### Webhook → Set → Respond to Webhook

```json
{
  "nodes": [
    {
      "id": "webhook-1",
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 2.1,
      "webhookId": "<uuid-v4>",
      "position": [240, 300],
      "parameters": {
        "httpMethod": "POST",
        "path": "my-endpoint",
        "responseMode": "responseNode",
        "onError": "continueRegularOutput"
      }
    },
    {
      "id": "set-1",
      "name": "Set",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [460, 300],
      "parameters": {
        "mode": "manual",
        "assignments": {
          "assignments": [
            { "id": "1", "name": "result", "value": "={{ $json.body }}", "type": "string" }
          ]
        }
      }
    },
    {
      "id": "respond-1",
      "name": "Respond to Webhook",
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1.1,
      "position": [680, 300],
      "parameters": {
        "respondWith": "json",
        "responseBody": "={{ $json }}"
      }
    }
  ],
  "connections": {
    "Webhook": { "main": [[{ "node": "Set", "type": "main", "index": 0 }]] },
    "Set": { "main": [[{ "node": "Respond to Webhook", "type": "main", "index": 0 }]] }
  }
}
```

---

## Key Files (do not modify unless instructed)

| File | Purpose |
|------|---------|
| `.mcp.json` | MCP server config with credentials |
| `.env` | Raw credentials (N8N_API_KEY, N8N_ENDPOINT, N8N_MCP_ENDPOINT) |
| `.claude/settings.local.json` | Claude Code project settings |
