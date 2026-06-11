# Research: sources/babeltrace/tests/cli/test_intersection.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_intersection.py`
- Purpose: checks `--stream-intersection` behavior against known trace fixtures.
- Key symbols/config: `_count_lines()` counts emitted events; `_run_cli()` optionally prepends `--stream-intersection`; parametrized cases define total event count, intersected count, or expected error.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils` and CTF fixture layout. Uses line count as proxy for event count, so it assumes stable pretty-printer output shape.
