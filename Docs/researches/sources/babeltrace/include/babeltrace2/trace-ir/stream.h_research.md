# Research: sources/babeltrace/include/babeltrace2/trace-ir/stream.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/stream.h`
- Purpose: Public API for stream instances, modeled as conceptual message timelines within a trace.
- Important symbols/configuration: Creation `bt_stream_create*()` based on whether the class auto-assigns IDs; class/trace borrow accessors; property accessors for numeric ID, optional name, and user attributes; refcount API and move/reset macros.
- Dependencies: Includes `babeltrace2/types.h`; bound to `bt_stream_class`, `bt_trace`, and `bt_value`.
- Integration role: Runtime instance of a stream class. Messages, packets, and clock snapshots conceptually belong to a stream even though the stream object itself does not store messages.
- Risks: Creation preconditions depend on the stream class’s automatic-ID mode and on trace uniqueness for a given class/ID pair. Returned user attributes are borrowed mutable map values; mutation after freezing is disallowed by “hot” preconditions.
- Study notes: The docs emphasize that clocks are represented on messages as snapshots, not as mutable clock objects reachable from streams. That distinction matters for understanding why stream APIs are mostly metadata/lifetime oriented.
