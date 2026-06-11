# Research: sources/babeltrace/tests/common-data/auto-src-comp-discovery/grouping/bt_plugin_test.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/common-data/auto-src-comp-discovery/grouping/bt_plugin_test.py`
- Purpose: test plugin defining multiple source component classes with distinct auto-discovery support/grouping rules.
- Key symbols/config: `TestIter` emits only stream-beginning/end messages with stream names derived from component class and sorted basename inputs; `Base` creates a trace/stream class and stores `inputs`; `TestSourceExt`, `TestSourceSomeDir`, `TestSourceABCDE` implement `_user_query("babeltrace.support-info", ...)` with weights/groups; `TestSourceNoQuery` intentionally has no query method.
- Dependencies/integration/risks: depends on `os` and `bt2`; integration target is CLI auto source discovery. Important study point: support-info can return `0`, `1`, `1.0`, or dicts with `weight`/`group`, and the directory source explicitly prevents recursion into `"some-dir"`.
