# Research: sources/bcc/tools/nodestat.sh

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/nodestat.sh`
- Purpose: wrapper for `tools/lib/ustat.py -l node`.
- Important symbols/config: forwards all args to the generic stats helper.
- Dependencies/integration: Node-specific activity stats frontend.
- Risks/study notes: semantics are entirely in `ustat.py`.
