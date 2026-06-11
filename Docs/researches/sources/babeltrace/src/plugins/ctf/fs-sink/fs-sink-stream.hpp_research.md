# Research: sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/fs-sink-stream.hpp`
- Purpose: declares the per-output-stream state object used while consuming Babeltrace messages and writing CTF packets.
- Important symbols: `struct fs_sink_stream`; nested `packet_state`, `prev_packet_state`, `discarded_events_state`, `discarded_packets_state`; `next_packet_offset_bytes`; API declarations for create/destroy/open/write/close.
- Dependencies: `bt_ctfser`, GLib strings, stdio `FILE`, Babeltrace stream/packet/event types, and `bt2c::Logger`.
- Integration role: shared contract between `fs-sink.cpp` message handlers and `fs-sink-stream.cpp` serialization logic.
- Risks: many correctness checks rely on sentinel values like `UINT64_C(-1)` being initialized and preserved consistently. The struct stores weak `ir_stream` and translated `sc` pointers, so destruction order with trace/stream hash tables matters.
- Study notes: the discarded-events/packets sub-states exist solely for CTF 1.8 compatibility validation, not binary writing; the actual packet stream state is mostly in `packet_state`.
