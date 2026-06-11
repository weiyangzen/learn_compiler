# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.cpp`
- Purpose: owns per-stream file output, serializes packets/events/fields into CTF binary data, and optionally writes LTTng packet index entries.
- Important symbols: `fs_sink_stream_create/destroy`, `fs_sink_stream_open_packet`, `fs_sink_stream_write_event`, `fs_sink_stream_close_packet`; recursive `write_field()` dispatch and type-specific writers (`write_bool_field`, `write_sequence_field`, `write_variant_field`, etc.); index helpers `write_index_header()` and `write_index_packet_entry()`.
- Dependencies: `bt_ctfser` for bit/byte-level packet writing, Babeltrace field accessors, GLib strings/tables, `lttng-index.hpp` for on-disk index structs/constants, and `try_translate_stream_class_trace_ir_to_ctf_ir()` for schema lookup.
- Integration role: this is the runtime data path behind `fs-sink.cpp` message handlers. It consumes the translated `fs_sink_ctf_*` metadata model and emits actual stream files plus `.idx` companions.
- Risks: serialization assumes writer-side layout matches translated metadata exactly, especially for generated option/variant selectors and dynamic lengths. `write_event_header()` hardcodes 64-bit event IDs/timestamps. `write_packet_context()` rewrites reserved packet context members in place, so any mismatch with metadata generation would corrupt trace readability.
- Study notes: streams without packets are wrapped in artificial packets capped around 4 MiB. Static/dynamic blobs bypass element recursion and write raw bytes directly, unlike arrays/sequences.
