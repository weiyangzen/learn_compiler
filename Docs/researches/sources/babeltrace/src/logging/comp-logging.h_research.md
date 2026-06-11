# Research: sources/babeltrace/src/logging/comp-logging.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/logging/comp-logging.h`
Adds component-aware logging macros on top of the generic logging layer, prepending component or component-class names and offering “append cause” variants that also feed the thread-local error stack. It depends on public component APIs (`bt_component_get_name()`, `bt_component_class_get_name()`, self-component conversions) plus the lower-level `logging/log.h` macros. Risk: `BT_COMP_CLASS_LOG_ERRNO` appears malformed, with a missing comma before `##__VA_ARGS__`, so that macro is a likely compile-time or call-site formatting bug.
