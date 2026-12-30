# Changelog

All notable changes to the Wapliss WhatsApp plugin for ChatGPT. Created and
maintained by netdigitaltech.

## 1.1.0 (2026-12-30)

- Skill and README now match the server: 22 tools, adding `reply_message`,
  `send_reaction`, `edit_message`, `delete_message`, `mark_read` and
  `set_typing`. Deleting and editing need a clear yes from the user.
- The skill reads the `status` of each send (`sent`, `queued`, `failed`) and
  explains plan limits (`plan_limit`, `new_contact_limit`) instead of retrying.
- README: current Free plan (3 chats you choose, 30 days, 200 assistant reads
  per day, 10 full files per week), the new-contact limit, 120 calls per minute
  and direct links to the guides.
- Same MCP server URL and sign-in.
- Not submitted to OpenAI yet: the version under review is still 1.0.2.

## 1.0.2 (2026-11-24)

- Review test cases updated for the reviewer account: send tests go only to
  the account's own number. Same tools as 1.0.1. Submitted for OpenAI review.

## Documentation (2026-11-10)

- README rewritten with compatibility table, quick start, example prompts, FAQ,
  troubleshooting and links to the other Wapliss plugins.

## 1.0.1 (2026-11-10)

- Review test cases in the required format, `$schema`, brand color and
  category. Submitted for OpenAI review.

## 1.0.0 (2026-11-10)

- First version: Agent Plugins manifest, remote MCP server
  `https://wapliss.com/mcp` (OAuth 2.1) and the `wapliss-whatsapp` skill.
