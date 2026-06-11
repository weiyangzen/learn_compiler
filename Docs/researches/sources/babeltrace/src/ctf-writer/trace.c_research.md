# Research: sources/babeltrace/src/ctf-writer/trace.c

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/ctf-writer/trace.c`
- Purpose: implements the CTF writer trace object lifecycle, trace/stream-class assembly, semantic validation gates, metadata serialization, and exported `bt_ctf_trace_*` wrappers over the common trace core.
- Important symbols: `bt_ctf_trace_common_initialize/finalize`, setters for name/UUID/environment/native byte order/packet header type, `bt_ctf_trace_common_add_stream_class()`, semantic validators `packet_header_field_type_is_valid()`, `packet_context_field_type_is_valid()`, `event_header_field_type_is_valid()`, and metadata builders `append_trace_metadata()`, `append_env_metadata()`, `bt_ctf_trace_get_metadata_string()`.
- Dependencies: GLib containers/strings, object refcount helpers, attribute/value APIs, field-type introspection/serialization, stream/stream-class/event-class APIs, clock-class APIs, validation/visitor helpers, and UUID/byte-order helpers.
- Integration role: this is the central coordinator between author-facing trace configuration and lower-level field-type validation; when a stream class is added it validates trace, stream class, and each event class, may assign stream IDs, may auto-map clock classes, replaces validated field types, and freezes objects on success.
- Risks: semantics are enforced late in `add_stream_class()`, so misconfigured field types can survive until freeze time; environment mutation rules differ once frozen; `next_stream_id` overflow is checked but only after increment/use; metadata generation requires byte order to be fully resolved and silently skips unsupported env value types.
- Study notes: follow the success path in `bt_ctf_trace_common_add_stream_class()` carefully; it is the core control-flow hub for ownership transfer, validation-output replacement, freezing, and final parent linkage.
