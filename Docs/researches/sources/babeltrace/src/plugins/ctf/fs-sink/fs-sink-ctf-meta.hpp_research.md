# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-ctf-meta.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-ctf-meta.hpp`
- Purpose: defines the sink’s internal “CTF IR” object model used between Babeltrace trace IR translation and final serialization/metadata emission. It models field classes, event classes, stream classes, and traces, plus constructors/destructors and typed downcasts.
- Important symbols: `fs_sink_ctf_field_class_type`; base/derived field-class structs (`*_int`, `*_struct`, `*_sequence`, `*_option`, `*_variant`); ownership helpers like `fs_sink_ctf_field_class_*_create*()` and `fs_sink_ctf_field_class_destroy()`; container helpers for struct members and variant options; `fs_sink_ctf_event_class`, `fs_sink_ctf_stream_class`, `fs_sink_ctf_trace`.
- Dependencies: GLib containers/strings (`GArray`, `GPtrArray`, `GHashTable`, `GString`), Babeltrace field/stream/trace APIs, UUID generation, and `BT_ASSERT*`/`bt_common_abort()` for defensive checks.
- Integration role: this header is the shared schema for `translate-trace-ir-to-ctf-ir.cpp`, `fs-sink-stream.cpp`, and both metadata emitters (`translate-ctf-ir-to-tsdl.cpp`, `translate-ctf-ir-to-json.cpp`).
- Risks: `fs_sink_ctf_field_class_destroy()` has no explicit `STATIC_BLOB` or `DYN_BLOB` cases even though those types are constructed elsewhere; destroying those objects would currently fall into `bt_common_abort()`. Also, many members are documented as weak pointers into trace IR, so lifetime assumptions depend on higher-level destruction ordering.
- Study notes: alignment is computed and propagated in this layer, so later writers rely on these precomputed `alignment`, `tag_is_before`, and `length_is_before` decisions rather than re-deriving layout from trace IR.
