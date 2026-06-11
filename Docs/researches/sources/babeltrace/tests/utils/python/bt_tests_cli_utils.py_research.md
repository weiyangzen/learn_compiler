# Research: sources/babeltrace/tests/utils/python/bt_tests_cli_utils.py

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/python/bt_tests_cli_utils.py`
Provides Python helpers for invoking the built `babeltrace2` CLI and asserting expected `sink.text.details` output. Important pieces are `cli_params_from_obj`, `CliParams`, `run_cli`, and `run_cli_sink_text_details_test`; dependencies are `pathlib`, `subprocess`, `textwrap`, environment-sensitive plugin path joining, and `bt_tests_utils.run`. Risks/study notes: CLI param serialization does not escape special characters in strings, and expectation rewrite behavior is gated by `BT_TESTS_WRITE_EXPECTED`.
