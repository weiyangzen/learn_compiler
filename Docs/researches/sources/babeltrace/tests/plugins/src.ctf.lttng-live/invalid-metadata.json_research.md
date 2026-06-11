# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/invalid-metadata.json

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/invalid-metadata.json`
- Purpose/key symbols: Mock live-session listing containing a trace path to `1/live/invalid-metadata/`.
- Dependencies/integration: Serves as input data for negative live-source tests around metadata parsing failures.
- Risks/study notes: Minimal fixture; its utility depends entirely on the target trace contents referenced by `path`.
