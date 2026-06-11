# Research: sources/babeltrace/include/babeltrace2-ctf-writer/writer.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/writer.h`
Purpose: legacy high-level writer API for producing CTF traces on disk. Important symbols: `bt_ctf_writer_create()`, `bt_ctf_writer_get_trace()`, `bt_ctf_writer_create_stream()`, environment-field setters, `bt_ctf_writer_add_clock()`, `bt_ctf_writer_get_metadata_string()`, `bt_ctf_writer_flush_metadata()`, `bt_ctf_writer_set_byte_order()`, and compatibility refcount wrappers. Dependencies: includes field types, stream class, stream, and trace headers. Integration role: top-level façade wrapping trace metadata, stream creation, and metadata serialization. Risks/study notes: metadata string ownership is transferred to the caller; byte-order API forbids `BT_CTF_BYTE_ORDER_NATIVE`, which is a semantic gotcha for users expecting host-endian shorthand.
