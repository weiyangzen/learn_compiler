# Research: sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.cpp`
- Purpose: Implements the small `Buf` utility used by mediums and raw-data items.
- Important symbols: `Buf::Buf(addr, size)` asserts byte-granular size; `Buf::slice(offset)` returns a tail view with pointer arithmetic and reduced `DataLen`.
- Dependencies: Only depends on `medium.hpp`, `common/assert.h`, and `bt2c::DataLen`.
- Integration role: Supports zero-copy reads by letting decoders request subviews into a medium-provided memory region.
- Risks: Visible checks only enforce `!hasExtraBits()` and bounds; header comments promise stronger preconditions (`addr != nullptr`, non-zero size) than the implementation enforces.
- Study notes: `slice()` is byte-oriented only; bit-granular slicing is explicitly rejected by the debug assertions.
