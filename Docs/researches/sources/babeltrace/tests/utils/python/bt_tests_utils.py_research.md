# Research: sources/babeltrace/tests/utils/python/bt_tests_utils.py

Source group: `group-000046-fca102391379`
Grouped report: `Docs/researches/groups/group-000046-fca102391379_research.md`

## `sources/babeltrace/tests/utils/python/bt_tests_utils.py`
Core Python test utility module for OS detection, subprocess execution, bt2 graph construction, sink-based conversions, build-path mapping, event collection, and plugin/component lookup. Important symbols include `OsType`, `run`, `SinkComponentSpec`, `convert`, `convert_sink_text_details_test`, `build_dir_of_source_file`, `tcmi_events`, `CompClsType`, and `find_comp_cls_in_path`; it integrates the test harness with built executables, plugins, and direct `bt2` graph APIs. Risks: `run()` always captures and replays stderr, graph building assumes `utils.muxer` and one-port filter chaining, and there is duplicated CLI-param serialization logic matching `bt_tests_cli_utils.py`.
