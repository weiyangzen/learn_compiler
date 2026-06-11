# Research: sources/babeltrace/tests/common-data/auto-src-comp-discovery/params-log-level/bt_plugin_test.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/common-data/auto-src-comp-discovery/params-log-level/bt_plugin_test.py`
- Purpose: test plugin for verifying parameter propagation, logging-level propagation, and Python object passing into discovered source components.
- Key symbols/config: `TestIter` names streams based on `params["what"]`: either sorted `test-*` items, `self._component.logging_level`, or raw `obj`; `Base` stores `params`, `obj`, and a stream class in output-port user data; `TestSourceA` and `TestSourceB` match `aaa*` and `bbb*` files via support-info with grouping.
- Dependencies/integration/risks: depends on `os` and `bt2`; used by both params and log-level CLI tests. Assertions inside `TestIter` make this plugin intentionally strict about expected object types and `what` modes.
