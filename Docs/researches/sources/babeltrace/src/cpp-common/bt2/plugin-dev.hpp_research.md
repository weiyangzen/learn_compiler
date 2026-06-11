# Research: sources/babeltrace/src/cpp-common/bt2/plugin-dev.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/plugin-dev.hpp`
- Purpose: macro layer for registering C++ plugin component classes and associated message iterator callbacks with Babeltrace’s C plugin macros.
- Important symbols: `BT_CPP_PLUGIN_SOURCE_COMPONENT_CLASS_WITH_ID`, `BT_CPP_PLUGIN_FILTER_COMPONENT_CLASS_WITH_ID`, `BT_CPP_PLUGIN_SINK_COMPONENT_CLASS_WITH_ID`, plus `_AUTO`-style shorthand macros without explicit IDs.
- Dependencies/integration: hard-wired to `internal/comp-cls-bridge.hpp`; expects a user component class and, for source/filter, a nested `MessageIterator` type.
- Risks/study notes: macro expansion hides a large implicit interface contract, so compile errors can be opaque; registration order and exact method availability are fixed by macro bodies.
