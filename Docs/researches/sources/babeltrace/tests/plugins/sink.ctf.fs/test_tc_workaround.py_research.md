# Research: sources/babeltrace/tests/plugins/sink.ctf.fs/test_tc_workaround.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/sink.ctf.fs/test_tc_workaround.py`
- Purpose/key symbols: Verifies the Trace Compass `cpu_id` metadata workaround under different `ctf-version` and `create-lttng-index` settings. `_Src` creates a packet context field with member `cpu_id`.
- Dependencies/integration: Uses `sink.ctf.fs` output metadata bytes as the test oracle, not round-tripped events.
- Risks/study notes: The distinction between escaped `_cpu_id` and unescaped `cpu_id` is asserted bytewise. This is a narrow compatibility contract for downstream tooling, especially in CTF 1.8.
