# Research: sources/babeltrace/src/bindings/python/bt2/bt2/component.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/component.py`
Purpose: core Python binding layer for Babeltrace components and component classes, covering both native-wrapped components and Python-authored user components. Important symbols: `_ComponentClassConst`/`_ComponentConst` hierarchies, `_ComponentPorts`, `_UserComponentType` metaclass, `_UserSourceComponent`/`_UserFilterComponent`/`_UserSinkComponent`, plus helpers such as `_create_component_from_const_ptr*()` and `_trim_docstring()`. Dependencies/integration: heavily couples to `native_bt` for pointer conversion, refcounting, graph/component-class creation, and to sibling wrappers (`port`, `value`, `message_iterator`, `trace_class`, `clock_class`, `integer_range_set`, `query_executor`). Risks/study notes: lifecycle correctness depends on matching `_get_ref/_put_ref` and borrowed/self-pointer conversions; `_UserComponentType` enforces interface contracts at class creation time, parses docstrings into description/help, forbids direct Python instantiation, and exposes native callbacks for query/MIP negotiation/finalization/port-connect events.
