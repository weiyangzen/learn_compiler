# Research: sources/babeltrace/tests/cli/test_auto_src_comp_discovery_log_level.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_log_level.py`
- Purpose: validates how `--log-level` is assigned to auto-discovered source components when one input expands to one or multiple sources.
- Key symbols/config: fixture `plugin_dir`; helper `_run_log_level_test()`; four parametrically different scenarios asserting rendered stream names like `TestSourceA: LoggingLevel.DEBUG`.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils` and the test plugin under `common-data/auto-src-comp-discovery/params-log-level`. These tests encode precedence/override rules for overlapping discovery groups; regressions will appear as changed component naming in sink output.
