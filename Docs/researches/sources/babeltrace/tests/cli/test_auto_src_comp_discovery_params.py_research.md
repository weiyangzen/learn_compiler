# Research: sources/babeltrace/tests/cli/test_auto_src_comp_discovery_params.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_params.py`
- Purpose: companion to the log-level tests, but for component parameters applied to discovered source components.
- Key symbols/config: `_run_params_test()` and four scenarios using `btu_cli.CliParams(...)`; expected stream names reflect merged `test-*` parameters.
- Dependencies/integration/risks: same plugin dependency as the log-level file. Important study point is parameter merge precedence when a component is selected by both a single-input group and a broader multi-input group.
