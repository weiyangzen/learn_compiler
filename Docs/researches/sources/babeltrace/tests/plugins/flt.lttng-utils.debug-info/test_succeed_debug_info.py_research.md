# Research: sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_succeed_debug_info.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.lttng-utils.debug-info/test_succeed_debug_info.py`
- Purpose/key symbols: End-to-end tests for the `lttng-utils.debug-info` filter component. It compares `sink.text.details` output with and without the filter and checks one trace with explicit expected enriched output.
- Dependencies/integration: Uses Python `bt2` component classes, `bt_tests_utils.convert*`, temporary files, MIP-version parametrization, and the `lttng-utils` plugin’s `debug-info` filter.
- Risks/study notes: The comparison tests assert the filter is transparent when traces lack debug-info fields. The explicit trace test hard-codes an x86-64 target-prefix, so coverage is architecture-focused rather than generic.
