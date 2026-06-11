# Research: sources/bcc/tools/javagc.sh

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/javagc.sh`
- Purpose: wrapper for `tools/lib/ugc.py -l java`.
- Important symbols/config: forwards all CLI args.
- Dependencies/integration: Java-specific GC tracing entrypoint.
- Risks/study notes: no local validation or quoting safeguards beyond shell default expansion.
