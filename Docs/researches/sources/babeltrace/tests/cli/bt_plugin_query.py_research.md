# Research: sources/babeltrace/tests/cli/bt_plugin_query.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/bt_plugin_query.py`
- Purpose: plugin backing `babeltrace2 query` tests, especially parameter ordering and query failure propagation.
- Key symbols/config: `SourceWithQueryThatPrintsParams._user_query()` returns `f"{obj}:{to_string(params)}"` unless `obj == "please-fail"`, in which case it raises `ValueError("catastrophic failure")`; plugin name is `"query"`.
- Dependencies/integration/risks: depends on `bt2` and `cli_params_to_string`; no streaming behavior is exercised. Useful for studying how Python query exceptions are surfaced by the CLI.
