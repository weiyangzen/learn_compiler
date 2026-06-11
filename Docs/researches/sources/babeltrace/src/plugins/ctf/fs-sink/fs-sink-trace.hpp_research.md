# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-trace.hpp`
- Purpose: declares the per-trace state object that owns translated CTF IR, output paths, and live stream table.
- Important symbols: `struct fs_sink_trace` with `trace`, weak `ir_trace`, `ir_trace_destruction_listener_id`, `path`, `lttng_index_path`, `metadata_path`, and `streams`; APIs `fs_sink_trace_create/destroy` and `fs_sink_will_create_lttng_index`.
- Dependencies: GLib `GHashTable`/`GString`, Babeltrace trace APIs, and `bt2c::Logger`.
- Integration role: central object stored in `fs_sink_comp::traces`, referenced by stream creation and metadata generation.
- Risks: comments make clear that `ir_trace` is intentionally weak and lifetime is enforced through a destruction listener; misuse outside that pattern would leave dangling IR pointers.
- Study notes: the hash table owns `fs_sink_stream` instances, so removing a stream from the table is the close/free path.
