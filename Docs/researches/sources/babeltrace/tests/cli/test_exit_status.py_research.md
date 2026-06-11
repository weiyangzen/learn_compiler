# Research: sources/babeltrace/tests/cli/test_exit_status.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_exit_status.py`
- Purpose: end-to-end assertions for CLI exit codes using the dedicated test plugin.
- Key symbols/config: `_run_exit_status_test()` runs `-c src.test-exit-status.StatusSrc` with a `case` parameter; three test classes validate interrupt=`2`, error=`1`, stop=`0`, plus stdout/stderr expectations.
- Dependencies/integration/risks: integrates directly with `bt_plugin_test_cli_exit_status.py`; scoped fixtures avoid rerunning each scenario per assertion. Good reference for the CLI’s public exit-status contract.
