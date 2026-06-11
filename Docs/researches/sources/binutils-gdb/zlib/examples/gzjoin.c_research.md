# Research: sources/binutils-gdb/zlib/examples/gzjoin.c

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/examples/gzjoin.c`
- Purpose: joins multiple gzip files into a single gzip file that decompresses to the concatenation of all inputs, without recompressing payloads.
- Important symbols/configuration: buffered input type `bin`, helpers `gzhead()`, `zpull()`, `gzinit()`, and the main worker `gzcopy()`; it uses `inflate(..., Z_BLOCK)` to find block boundaries and `crc32_combine()` to merge member trailers.
- Dependencies: stdio/stdlib plus POSIX file APIs; public zlib APIs `inflateInit2`, `inflate`, `inflateEnd`, `crc32`, and `crc32_combine`.
- Integration role: demonstrates block-boundary-aware copying of raw deflate data and trailer recomputation for a single output member with a minimal gzip header.
- Risks: it assumes input gzip members are otherwise valid once they pass header parsing and decompression; correctness hinges on bit-level handling of the last-block bit and insertion of empty blocks to reach byte boundaries; output integrity depends on accurate `crc32_combine()` length accounting.
- Study notes: follow `gzcopy()` carefully: it both validates enough of the stream to locate safe splice points and edits the copied compressed data when clearing or preserving the final-block marker.
