# Research: sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.hpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/item-seq/medium.hpp`
- Purpose: Declares the byte-buffer abstraction (`Buf`), the `NoData` exception, and the abstract `Medium` interface for supplying trace bytes.
- Important symbols: `Buf::addr()`, `Buf::size()`, `Buf::slice()`, `Medium::buf(offset, minSize)`, and `Medium::UP`.
- Dependencies: Uses `<memory>`, `<cstdint>`, and `bt2c::DataLen`.
- Integration role: This is the data-source seam for item-sequence decoding; mediums own the memory, while decoders borrow short-lived `Buf` views and turn them into `RawDataItem`s or decoded values.
- Risks: Documentation is partly stale: it mentions `nextBuf()` and `seek()`, but the actual interface only exposes `buf()`. The contract also says each call invalidates the previous buffer, so consumers must not retain `Buf`-derived pointers across reads.
- Study notes: `Medium::buf()` is offset-based rather than cursor-based; the decoder is responsible for offset tracking.
