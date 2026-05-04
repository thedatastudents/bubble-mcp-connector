# Bubble.io MCP Connector

Connect Claude to any Bubble.io app. Read and write data, trigger backend workflows, analyse your schema, and generate test records — all in plain English, no code required.

**[Download the latest release →](../../releases/latest)**

---

## What it does

The connector exposes your Bubble app's Data API to Claude as a set of tools, resources, and prompts. Once installed, you can ask Claude things like:

- *"List all Orders where status is pending"*
- *"Create 10 realistic test User records"*
- *"Find Comment records whose parent post no longer exists"*
- *"Explain this invoice record in plain language"*
- *"Analyse my app's data schema and flag any relationship issues"*

Claude handles the API calls, pagination, field mapping, and error handling automatically.

---

## Installation

1. Download the latest `.mcpb` file from the [releases page](../../releases/latest)
2. Open Claude Desktop → **Settings → Extensions → Install from file**
3. Select the `.mcpb` file and follow the prompts
4. Enter your Bubble app URL, API token, and license key when asked

Claude Desktop will launch the connector automatically on startup.

> **Requirements:** Claude Desktop for macOS or Windows (latest version recommended). No additional software or runtimes required — everything is bundled in the `.mcpb` file.

---

## Getting your Bubble API token

1. Open your Bubble app editor
2. Go to **Settings → API**
3. Enable the Data API
4. Copy your API token

---

## Configuration

When you install the extension, Claude Desktop will prompt you for:

| Field | Required | Description |
|---|---|---|
| `bubble_url` | Yes | Your app's root URL — supports `bubbleapps.io` subdomains and custom domains |
| `api_token` | Yes | Found in your Bubble editor under **Settings → API** |
| `license_key` | No | Subscription ID from your purchase email. Omit for Free tier. |
| `environment` | No | `"live"` (default) or `"test"` |
| `data_types` | No | Comma-separated list of data type names to enable schema discovery |
| `name` | Yes | Short identifier used as the tool prefix, e.g. `my-app_list_records` |

Multi-app configurations are supported — Pro and above allows more than one app.

---

## Tools

Each tool is namespaced by app name, e.g. `my-app_list_records`.

| Tool | Tier | Description |
|---|---|---|
| `list_records` | Free | Paginate through records with optional sorting and filtering |
| `get_record` | Free | Fetch a single record by ID |
| `search_records` | Free | Find records where a field contains a search term |
| `get_schema` | Pro | Inspect field names and types for a data type |
| `list_workflows` | Pro | List registered backend API workflows |
| `create_record` | Pro | Create a new record |
| `update_record` | Pro | Update fields on an existing record |
| `delete_record` | Pro | Delete a record by ID |
| `trigger_workflow` | Pro | Run a backend API workflow with typed parameters |

### Filtering with constraints

`list_records` accepts a `constraints` parameter:

```json
[
  { "key": "status", "constraint_type": "equals", "value": "active" },
  { "key": "Created Date", "constraint_type": "greater than", "value": "2024-01-01T00:00:00.000Z" }
]
```

Supported constraint types: `equals`, `not equal`, `is_empty`, `is_not_empty`, `text contains`, `not text contains`, `greater than`, `less than`, `in`, `not in`, `contains`, `not contains`.

---

## Prompts

Prompts are pre-built agentic tasks you can invoke directly in Claude. They fetch data at call time and return a structured result — no additional setup needed.

### `analyze_app_schema`
Reads the full app schema and produces a structured report: data type overview, potential relationship issues (e.g. `*_id` fields stored as text), missing links between types, suspicious field names, a schema health score, and prioritised recommendations.

### `generate_test_data`
**Parameters:** `data_type` (required), `count` 1–50 (required), `strategy` `"realistic"` | `"explicit"` (optional, default `"realistic"`)

Fetches the schema, detects linked record fields, pre-fetches sample IDs, then creates the requested number of records with correctly typed values. Realistic strategy produces human-plausible names, emails, and dates. Explicit strategy produces clearly labelled test values (`"Test User 1"`, `"test1@example.com"`).

### `explain_record`
**Parameters:** `data_type` (required), `record_id` (required)

Fetches the record and resolves linked records one level deep, then writes a plain-language summary. Output reads like: *"This is an Order created on 15 Jan 2026. It belongs to User: Jane Smith. Current status: pending."*

### `find_orphaned_records`
**Parameters:** `data_type` (required), `linked_field` (required), `linked_type` (required)

Pages through all records of `data_type`, deduplicates linked IDs, and checks each against `linked_type`. Returns a structured report of records whose linked reference no longer exists, plus an explicit confirmation when none are found.

---

## Resources

The connector exposes MCP resources Claude can read directly:

| URI | Description |
|---|---|
| `bubble://schema` | Full schema for all registered data types — field names, types, and API quirks |
| `bubble://schema/{dataType}` | Schema for a single data type |
| `bubble://data/{dataType}` | First page of records from a data type |
| `bubble://data/{dataType}/{id}` | A specific record by ID |
| `bubble://subscription` | Current tier and feature limits |
| `bubble://constraint-types` | All supported constraint operators with descriptions |
| `bubble://info` | Connector version and feature list |

Claude reads `bubble://schema` automatically before write operations or complex queries.

---

## Subscription tiers

| Feature | Free (Starter) | Pro | Enterprise |
|---|---|---|---|
| Apps | 1 | Up to 5 | Unlimited |
| Records per call | 100 | 1,000 | 5,000 |
| Read access | ✅ | ✅ | ✅ |
| Write access | ❌ | ✅ | ✅ |
| Schema discovery | ❌ | ✅ | ✅ |
| Workflow triggers | ❌ | ✅ | ✅ |

Purchase a subscription at [thedatastudents.com](https://thedatastudents.com). Your license key arrives by email and is entered during installation.

---

## Bubble API notes

A few Bubble Data API behaviours worth knowing:

- **Dates** must be ISO 8601 strings: `"2024-06-15T09:30:00.000Z"`
- **List fields** require the full updated list on write — there is no append/remove operation
- **File and image fields** accept a publicly accessible URL string — binary uploads are not supported
- **Linked record fields** store and return the referenced record's `_id` as a plain string
- **Test vs live** — the connector routes requests to `/version-test/api/1.1/` when `environment` is set to `"test"`

---

## Privacy Policy

**Last updated: May 2025**

### Data collection

The Bubble.io MCP Connector does not collect, store, or transmit any personal data to TheDataStudents or any third party. All data processing occurs locally on your machine.

### What the connector accesses

The connector communicates exclusively with:
- **Your Bubble app's Data API** — using the API token and app URL you provide
- **TheDataStudents' license verification endpoint** — to validate your subscription key

No data from your Bubble app is ever sent to TheDataStudents.

### Credentials storage

Your API token and license key are stored in your operating system's secure keychain (macOS Keychain or Windows Credential Manager) by Claude Desktop. TheDataStudents does not have access to these values.

### License verification

When a license key is provided, the connector sends only the key itself to TheDataStudents' licensing service to verify its validity and determine the active tier. No app data, user data, or usage data is included in this request.

### Data retention

TheDataStudents retains no user data. License keys are stored solely for the purpose of subscription management and are deleted upon subscription cancellation.

### Third-party services

The connector has no third-party analytics, tracking, or telemetry. It does not connect to any service other than your Bubble app and the TheDataStudents licensing endpoint.

### Contact

For privacy enquiries, contact [hello@thedatastudents.com](mailto:hello@thedatastudents.com).

---

## Support

- **Email:** [hello@thedatastudents.com](mailto:hello@thedatastudents.com)
- **Website:** [thedatastudents.com](https://thedatastudents.com)
- **Issues:** Open a [GitHub issue](../../issues) for bug reports or feature requests

---

## License

Copyright © TheDataStudents. All rights reserved.

This software is proprietary and commercially licensed. Redistribution, resale, or use outside the terms of your purchase agreement is not permitted. For licensing enquiries contact [hello@thedatastudents.com](mailto:hello@thedatastudents.com).
