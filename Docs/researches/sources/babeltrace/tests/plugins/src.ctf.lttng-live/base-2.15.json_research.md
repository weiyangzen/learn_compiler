# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/base-2.15.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/base-2.15.json`
- Purpose/key symbols: Static session-list fixture describing one live session named `trace-with-index`, using a CTF2-style sample path under `2/succeed/...`.
- Dependencies/integration: Intended as mock input data for `src.ctf.lttng-live` tests or fixtures that emulate a relay/session listing response.
- Risks/study notes: Schema is simple but semantically important: session `id`, host metadata, timer frequency, client count, and trace path are the fields consumers will parse.
