# Research: sources/babeltrace/tests/plugins/src.ctf.fs/test_query_support_info.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.fs/test_query_support_info.py`
- Purpose/key symbols: Tests the `babeltrace.support-info` query object, mainly the reported `group` identity for session-rotation traces and zero weight for unusable input.
- Dependencies/integration: Queries the `ctf.fs` component class directly and feeds directory inputs from both CTF versions.
- Risks/study notes: The expected group strings encode trace identity semantics, especially UUID-derived grouping across rotated session directories.
