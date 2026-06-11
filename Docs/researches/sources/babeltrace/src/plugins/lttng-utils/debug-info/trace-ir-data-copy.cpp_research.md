# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-data-copy.cpp`
- Purpose: deep-copies Trace IR runtime objects and field values from input messages to output messages created by the debug-info filter.
- Important symbols/config: `copy_trace_content()`, `copy_stream_content()`, `copy_packet_content()`, and `copy_event_content()` clone object-level properties; `copy_field_content()` recursively handles scalar, struct, array, option, variant, and blob field classes, with MIP-1-specific trace namespace copying.
- Dependencies/integration: called from `trace-ir-mapping.cpp` and `debug-info.cpp` after compatible output metadata has been created.
- Risks/study notes: correctness depends on metadata-copy code producing field classes compatible enough for the many `BT_ASSERT_DBG` checks here; structure copying is by member name rather than index, which is important because the debug-info filter injects a new common-context member.
