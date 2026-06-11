# Research: sources/bpf-next/lib/zstd/compress/fse_compress.c

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/compress/fse_compress.c`
- Purpose: implements FSE table construction, normalized-count serialization, table-log selection, count normalization, RLE special-table generation, and stream compression using a prepared CTable.
- Important symbols/configuration: `FSE_buildCTable_wksp()` builds the encoder table and symbol transforms; `FSE_NCountWriteBound()` / `FSE_writeNCount()` serialize normalized counts; `FSE_optimalTableLog_internal()` and `FSE_normalizeCount()` choose/prepare distribution tables; `FSE_buildCTable_rle()` handles single-symbol cases; `FSE_compress_usingCTable_generic()` is the main reverse-order bitstream encoder.
- Dependencies: `mem.h`, `debug.h`, `hist.h`, `bitstream.h`, `fse.h`, `error_private.h`, `zstd_deps.h`, `bits.h`.
- Integration role: encoder-side counterpart to `fse_decompress.c`; also reused by Huffman header compression (`huf_compress.c`) for weight-table encoding.
- Risks: table/workspace sizes and alignment are strict; normalization has tricky fallback logic (`FSE_normalizeM2()`) for corner cases where rounding would break invariants. Compression returns `0` both for “doesn’t fit” and some non-error incompressible situations, so callers must distinguish that from `FSE_isError()`.
- Study notes: the file’s performance work mirrors the decoder: low-probability symbols are treated specially, and the symbol spread path has a branch-reduced fast case. The encoder consumes input backwards because FSE emits a LIFO-style bitstream.
