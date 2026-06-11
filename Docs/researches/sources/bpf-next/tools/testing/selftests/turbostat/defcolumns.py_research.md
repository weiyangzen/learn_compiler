# Research: sources/bpf-next/tools/testing/selftests/turbostat/defcolumns.py

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/turbostat/defcolumns.py`
Purpose: compares `turbostat` default header columns against the columns reported by `turbostat --list`, accounting for debug-only fields. Important symbols: `expected_columns_debug`, `expected_columns`, `timeout_argv`, and the two runs with and without `--debug`. Dependencies/integration: requires `turbostat` and `timeout`; it treats the first stdout line as authoritative schema. Risks/study notes: header normalization is string-based and assumes `--list` ordering matches runtime output ordering.
