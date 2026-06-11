# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions-2.15.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/list-sessions-2.15.json`
- Purpose/key symbols: Multi-session fixture with two `multi-domains` entries and one `trace-with-index`, mixing CTF2-ish paths and a `1/succeed/trace-with-index/` path.
- Dependencies/integration: Models a session-list response containing multiple sessions/domains for live source testing.
- Risks/study notes: The mixed version-looking paths suggest tests care more about listing semantics than strict uniform path versioning.
