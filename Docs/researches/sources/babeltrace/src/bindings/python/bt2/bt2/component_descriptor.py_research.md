# Research: sources/babeltrace/src/bindings/python/bt2/bt2/component_descriptor.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/component_descriptor.py`
Purpose: lightweight descriptor object for “component class + params + optional Python init object”, used when computing operative MIP versions or similar native set-based APIs. Important symbols: `_is_source_comp_cls()`, `_is_filter_comp_cls()`, `_is_sink_comp_cls()`, and `ComponentDescriptor`. Dependencies/integration: validates classes against `bt2_component` wrapper types, converts `params` through `bt2_value.create_value()`, and checks `native_bt.bt2_is_python_component_class()` before allowing arbitrary Python `obj`. Risks/study notes: type acceptance is intentionally broad across native-wrapped classes and Python subclasses; `obj` transport is explicitly blocked for non-Python component classes.
