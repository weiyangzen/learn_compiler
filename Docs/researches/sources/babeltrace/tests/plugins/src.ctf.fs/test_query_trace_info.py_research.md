# Research: sources/babeltrace/tests/plugins/src.ctf.fs/test_query_trace_info.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_trace_info.py`
- Purpose/key symbols: Extensive tests for the `babeltrace.trace-infos` query object: clock-class offsets, parameter type validation, generated port-name formatting, missing ranges, tracefile rotation ranges, and LTTng-specific timestamp quirks.
- Dependencies/integration: Uses direct query execution against `ctf.fs`, regex matching for port names, and many sample traces.
- Risks/study notes: This is a high-value spec for metadata/query consumers. It asserts exact numeric ranges after offset application and after LTTng quirk fixups, so implementation changes here are externally visible.
