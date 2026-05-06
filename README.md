# Claude Academic Writing Skills

Custom slash commands for Claude Code, designed for PhD students in educational psychology (AI in Education).

## Install

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/claude-academic-skills.git

# Copy skills to your Claude commands folder (create it if needed)
mkdir -p ~/.claude/commands
cp claude-academic-skills/*.md ~/.claude/commands/
```

Restart Claude Code — the commands appear automatically.

## Skills

| Command | Description |
|---------|-------------|
| `/search` | Search Scopus for literature based on your Methods & Results sections. Returns a tiered, annotated reading list. |
| `/litrev` | Write a full Literature Review section from your reading list. |
| `/litrev-write` | Draft or revise specific parts of the lit review. |
| `/litrev-coach` | Get coaching feedback on your literature review draft. |
| `/intro` | Write the Introduction section. |
| `/discussion` | Write the Discussion section. |
| `/method-coach` | Get coaching feedback on your Methods section. |
| `/structure-coach` | Review and improve the overall structure of your paper. |

## Usage example

```
/search ~/path/to/my-paper.pdf
```

Or paste your Methods and Results text directly after `/search`.

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or desktop app)
- `/search` requires a Scopus API key — add it to `~/.claude/settings.json`:

```json
{
  "env": {
    "SCOPUS_API_KEY": "your-key-here"
  }
}
```

Get a free Scopus API key at [dev.elsevier.com](https://dev.elsevier.com).
