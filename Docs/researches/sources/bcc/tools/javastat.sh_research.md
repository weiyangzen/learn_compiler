# Research: sources/bcc/tools/javastat.sh

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/javastat.sh`
- Purpose: wrapper for `tools/lib/ustat.py -l java`.
- Important symbols/config: same wrapper pattern.
- Dependencies/integration: Java-only activity stats frontend.
- Risks/study notes: behavior inherits `ustat.py`’s attach/detach-per-interval model.
