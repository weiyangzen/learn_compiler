# Research: sources/babeltrace/tests/cli/test_trace_copy.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_trace_copy.py`
- Purpose: validates that copying success traces through `sink.ctf.fs` yields readable traces with output equivalent to the originals.
- Key symbols/config: `_succeed_traces()` enumerates CTF v1 and v2 fixtures; `pytest_generate_tests()` expands cases dynamically; `_has_duplicate_timestamps()` decides whether text output must be sorted before comparison.
- Dependencies/integration/risks: depends on pytest and CLI utils. Comparison is based on pretty text output with `--no-delta`, so it verifies readback equivalence rather than binary identity; duplicate timestamps are a known normalization hazard handled explicitly.
