# Research: sources/babeltrace/tests/cli/bt_plugin_test_cli_exit_status.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/bt_plugin_test_cli_exit_status.py`
- Purpose: plugin that deterministically drives CLI exit-status paths for stop, interrupt, and generic error cases.
- Key symbols/config: `StatusIter.__next__()` interprets `case` from output-port user data: `"STOP"` raises `bt2.Stop`, `"INTERRUPTED"` sends `SIGINT` to self and waits for `_is_interrupted`, `"ERROR"` raises `TypeError`; `StatusSrc` forwards `params["case"]`.
- Dependencies/integration/risks: depends on `os`, `time`, `signal`, `bt2`; integration target is CLI process-level return code logic. The interrupt path is timing-sensitive and polls for up to 10 seconds, so failures can reflect graph interrupt propagation latency.
