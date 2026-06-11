# Research: sources/babeltrace/tests/cli/bt_plugin_params.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/bt_plugin_params.py`
- Purpose: test plugin for CLI parameter parsing and delivery into a sink component.
- Key symbols/config: `SinkThatPrintsParams.__init__()` adds input port `"in"` and prints `to_string(params)` immediately; `_user_consume()` raises `bt2.Stop` to terminate cleanly; plugin name is `"params"`.
- Dependencies/integration/risks: depends on `bt2` and local helper `cli_params_to_string.to_string`; integration point is `--params` syntax handling. Printing from constructor means tests observe initialization-time parameter state, not per-message behavior.
