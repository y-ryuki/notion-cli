# notion-cli

A fast CLI for searching and retrieving Notion content from your terminal.

## Features

- `notion search <query>` — Full-text search across pages and databases
- `notion get <page_id>` — Retrieve page content as Markdown
- `notion query <db_id>` — Query databases with filters and sorts

## Installation

```bash
pip install notion-cli
```

## Setup

1. Create a [Notion Integration](https://www.notion.so/my-integrations)
2. Set your token:

```bash
export NOTION_TOKEN="your-integration-token"
```

## Usage

```bash
# Search across all pages
notion search "meeting notes"

# Get a specific page as Markdown
notion get <page-id>

# Query a database
notion query <database-id> --filter '{"property": "Status", "status": {"equals": "In Progress"}}'
```

## Documentation

Design docs & decision logs: [brain/20_Projects/Active/notion-cli/](https://github.com/y-ryuki/brain/tree/main/20_Projects/Active/notion-cli/)

## License

MIT
