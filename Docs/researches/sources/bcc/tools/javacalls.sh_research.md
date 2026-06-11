# Research: sources/bcc/tools/javacalls.sh

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/javacalls.sh`
- Purpose: thin wrapper that forwards to `tools/lib/ucalls.py -l java`.
- Important symbols/config: computes `lib=$(dirname $0)/lib` and execs the Python helper with the caller’s arguments.
- Dependencies/integration: packaging and UX shim for Java-specific entrypoint.
- Risks/study notes: no logic beyond path resolution; behavior is fully defined by `ucalls.py`.
