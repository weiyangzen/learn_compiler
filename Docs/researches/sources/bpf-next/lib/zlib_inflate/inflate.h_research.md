# Research: sources/bpf-next/lib/zlib_inflate/inflate.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inflate.h`
- Internal inflate state definition and mode enum; provides the persistent state carried across `zlib_inflate()` calls.
- Important symbols are `inflate_mode`, `struct inflate_state`, the `codes[ENOUGH]` decode-table storage, and `REVERSE()` for checksum/trailer byte order.
- Study note: this header is the best map of inflate’s state machine and memory footprint, including the embedded dynamic Huffman workspace.
