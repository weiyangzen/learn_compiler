# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/conftest.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/conftest.py`
- Purpose/key symbols: Defines a module-scoped pytest fixture `live_comp_cls()` returning the `ctf` plugin’s `lttng-live` source component class.
- Dependencies/integration: Pure Python `bt2.find_plugin("ctf").source_component_classes["lttng-live"]`.
- Risks/study notes: Thin fixture layer, but centralizes component-class lookup for live-plugin tests.
