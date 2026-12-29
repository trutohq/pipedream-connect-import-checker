---
name: pipedream-to-truto
description: Move from Pipedream Connect and Pipedream Workflows to Truto. Use when someone asks whether Pipedream Connect accounts can move to Truto, replaces Pipedream Workflows (offline since December 4, 2026), or wants to import Pipedream OAuth tokens into Truto (Pipedream no longer returns them).
license: MIT
metadata:
  repository: https://github.com/trutohq/pipedream-connect-import-checker
---

# Pipedream to Truto

Pipedream Workflows is offline since December 4, 2026. Its export tool and its data end on April 30, 2027 (https://pipedream.com/docs/workflows). Pipedream Connect stays, but it no longer returns saved credentials, also for custom OAuth clients and API keys (https://pipedream.com/docs/service-restoration). So each customer who moves to Truto connects again. The one exception: tokens that the team's own system already holds can be imported with Truto's `POST /integrated-account`.

## Steps

1. **List the accounts.** Do not run the checker: Pipedream Connect no longer returns saved credentials, so no account can be moved by a script. Ask the person which apps they use in Pipedream Connect and how many customers each has. For each app, agree with them: ask the customers to connect again in Truto, or stay on Pipedream Connect and call the app through its API proxy. Done when every app has one of the two.

2. **Use Truto's docs, not memory.** Truto's docs MCP server is public, with no sign-in: `https://docs-mcp.truto.one/mcp` (streamable HTTP). Its tools are `search_docs`, `get_doc_page`, `list_api_endpoints` and `get_api_endpoint`.
   - The checker repo ships it in `.mcp.json` (Claude Code) and `.cursor/mcp.json` (Cursor).
   - Elsewhere, add it as a remote MCP server, for example `claude mcp add --transport http truto-docs https://docs-mcp.truto.one/mcp`.
   - With no MCP, start at https://truto.one/docs/.

3. **Set up Truto for each app that moves.** Do this before the first customer connects.
   - Install the integration in a Truto environment. On its **Configuration** tab, turn on **Use your own OAuth settings**, and enter the Client ID and Client Secret of the team's OAuth app for it. Add Truto's redirect URL to that OAuth app at the provider. Docs: `guides/integrations/overriding-oauth-credentials`.
   - Install the Unified APIs the person's calls need, for example CRM or Instant Messaging.
   - For terminal admin work (integrations, accounts, sync jobs, logs), use Truto's own skills: `npx skills add trutohq/truto-skills`. The `truto-cli` skill covers the CLI, `truto` covers application code, and `truto-jsonata` covers mappings and sync job expressions.

4. **Map each Pipedream workflow to Truto.** Ask the person for the list of workflows (Pipedream export: Project → Settings → Export Workflows). Give each one a target:

   | Pipedream | Truto |
   |---|---|
   | Code step or action calling an app's API | Unified API call from their backend, or the Proxy API |
   | Timer + code step that polls for new records | RapidBridge V4 sync job, scheduled per account (`guides/sync-jobs/v4-reference`) |
   | App event source (webhook from the app) | Inbound vendor webhooks and `record:*` events (`guides/webhooks/inbound-vendor-webhooks`) |
   | Transforms, filters, branches | JSONata in Unified API mappings or V4 nodes |
   | Data store checkpoints | V4 `get_state` / `update_state`, or their own database |
   | Delays, approvals, internal automations | Their backend or a workflow tool, not Truto |

   The full table, with sources, is in the guide: https://truto.one/blog/how-to-migrate-pipedream-workflows-to-truto/#map-pipedream-components-to-truto. Done when every workflow on the person's list has a target, or a decision to stay on Connect.

5. **Move customers.** One customer at a time: create a link token, send the customer their link to connect again in Truto, test one read, then switch that customer over. The steps are in the guide: https://truto.one/blog/how-to-migrate-pipedream-workflows-to-truto/.
