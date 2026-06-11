# Research: sources/babeltrace/src/plugins/common/param-validation/param-validation.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/plugins/common/param-validation/param-validation.h`
Defines the descriptor schema for validation: map entry lists, array bounds, string choices, custom validators, status codes, and small C++ convenience constructors. `BT_PARAM_VALIDATION_MAP_VALUE_ENTRY_END` terminates descriptor arrays, and `BT_PARAM_VALIDATION_INFINITE` expresses no max array length. Study note: custom validators override all other descriptor fields and must call `bt_param_validation_error()` themselves to populate context-rich messages.
