# Research: sources/babeltrace/tests/cli/test_help.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_help.py`
- Purpose: verifies `babeltrace2 help` success and failure behavior for plugins and component classes.
- Key symbols/config: separate test classes cover known plugin (`ctf`), known component (`src.ctf.fs`), missing argument, extra arguments, unknown plugin, unknown component under known plugin, and unknown plugin in component descriptor.
- Dependencies/integration/risks: depends on `bt_tests_cli_utils`; assertions check both exit status and whether stdout falls back to plugin help on partial lookup failure. String matching is exact enough to encode current UX wording.
