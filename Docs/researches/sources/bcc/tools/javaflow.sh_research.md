# Research: sources/bcc/tools/javaflow.sh

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/javaflow.sh`
- Purpose: wrapper for `tools/lib/uflow.py -l java`.
- Important symbols/config: same `lib` path pattern as other shell shims.
- Dependencies/integration: exposes Java-only method flow tracing without requiring the user to pass `-l java`.
- Risks/study notes: all semantics live in `uflow.py`.
