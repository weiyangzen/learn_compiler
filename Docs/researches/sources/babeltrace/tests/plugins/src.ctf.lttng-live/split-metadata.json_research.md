# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/split-metadata.json

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/split-metadata.json`
Purpose: config for simulating metadata arriving in multiple sections, including an empty section. Important configuration: one trace, empty `beacons` object, and `metadata-sections` with line/timestamp checkpoints plus the `"empty"` sentinel between concrete sections. Integration role: drives `_parse_metadata_sections_config()` and `_split_metadata_sections()` to emulate relay responses where metadata temporarily exists but has zero payload. Risk note: section line numbers and timestamps must be strictly increasing or the parser asserts.
