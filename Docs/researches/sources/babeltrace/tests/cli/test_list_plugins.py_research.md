# Research: sources/babeltrace/tests/cli/test_list_plugins.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_list_plugins.py`
- Purpose: validates `list-plugins` output formatting for the Python plugin defined next to it.
- Key symbols/config: module-scoped `cli_run`; `_extract_plugin_section()` finds a named block in stdout; `test_plugin_entry_content()` compares exact multi-line text including path, version `1.2.3bob`, metadata, and component class names.
- Dependencies/integration/risks: depends on regex, `textwrap`, `bt_tests_utils`, and `bt_tests_cli_utils`. Very formatting-sensitive: path rendering, section ordering, and component labeling are part of the tested contract.
