# Research: sources/babeltrace/tests/cli/test_auto_src_comp_discovery_grouping.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_auto_src_comp_discovery_grouping.py`
- Purpose: pytest for automatic source-component discovery grouping behavior in the CLI `convert` command.
- Key symbols/config: calls `btu_cli.run_cli_sink_text_details_test()` with inputs `"ABCDE"`, a trace directory, and a non-matching string; compares stdout to `convert-auto-src-comp-discovery-grouping.expect`.
- Dependencies/integration/risks: depends on `bt_tests_utils` and `bt_tests_cli_utils`; plugin path is `common-data/auto-src-comp-discovery/grouping`. Also asserts a specific warning on `stderr`, so it validates both grouping results and unmatched-input diagnostics.
