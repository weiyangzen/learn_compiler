# Research: sources/babeltrace/src/bindings/python/bt2/bt2/port.py

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/port.py`
- Purpose: Python wrappers for const ports and self-component ports, including connection lookup and user data access.
- Important symbols: `_PortConst`, `_InputPortConst`, `_OutputPortConst`, `_UserComponentPort`, `_UserComponentInputPort`, `_UserComponentOutputPort`, plus `_PORT_TYPE_TO_PYCLS` mappings.
- Dependencies/integration: uses native cast helpers like `port_input_as_port_const` and `self_component_port_*_as_self_component_port`; `user_data` exposes the Python object stored by native component code.
- Risks/study notes: port type dispatch is runtime-based and raises `TypeError` on unknown enum values; user data lifetime depends on the manual decref paths in native component finalizers.
