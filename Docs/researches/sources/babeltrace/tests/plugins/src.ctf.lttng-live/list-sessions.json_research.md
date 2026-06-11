# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions.json`
- Purpose/key symbols: Non-2.15 counterpart to `list-sessions-2.15.json`, with all sample paths under `1/succeed/...`.
- Dependencies/integration: Another static session-list response fixture for live listing behavior.
- Risks/study notes: Like the other JSON fixtures, its structure defines the contract more than any code does; changes affect any parser assumptions in live-source tests.
