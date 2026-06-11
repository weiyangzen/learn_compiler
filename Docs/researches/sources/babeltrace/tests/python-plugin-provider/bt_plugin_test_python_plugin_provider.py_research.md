# Research: sources/babeltrace/tests/python-plugin-provider/bt_plugin_test_python_plugin_provider.py

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/python-plugin-provider/bt_plugin_test_python_plugin_provider.py`
Purpose: tiny Python plugin module used to verify plugin discovery/metadata extraction. Important symbols: `MyIter`, `MySource`, `MyFilter`, `MySink`, and `bt2.register_plugin(..., "sparkling", ...)`. Dependencies/integration: relies on `bt2` decorator-based component registration and is loaded by path in the companion test. Study note: component classes are intentionally no-op; the interesting surface is plugin metadata and class exposure.
