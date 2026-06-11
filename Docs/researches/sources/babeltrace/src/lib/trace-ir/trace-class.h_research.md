# Research: sources/babeltrace/src/lib/trace-ir/trace-class.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/trace-class.h`
Defines `struct bt_trace_class`: shared base, effective `mip_version`, owned `user_attributes`, `stream_classes`, automatic-ID policy flag, destruction listener array, and `frozen` state. Like stream/trace headers, `bt_trace_class_freeze` is a no-op outside `BT_DEV_MODE`. ABI note: this header fixes the internal layout used across the trace IR implementation, including listener storage and the stream-class registry container type.
