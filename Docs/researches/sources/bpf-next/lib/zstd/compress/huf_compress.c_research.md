# Research: sources/bpf-next/lib/zstd/compress/huf_compress.c

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/compress/huf_compress.c`
- Purpose: Huffman encoder implementation, including weight-table compression, canonical CTable construction, table serialization/deserialization, repeated-table heuristics, and 1X/4X bitstream encoders with optional BMI2 dispatch.
- Important symbols/configuration: workspace alignment helper `HUF_alignUpWorkspace()`; `HUF_compressWeights()` uses FSE to compress Huffman weights; `HUF_readCTableHeader()` / `HUF_writeCTableHeader()` and `HUF_writeCTable_wksp()` / `HUF_readCTable()` handle serialized table format; tree-building pipeline `HUF_sort()`, `HUF_buildTree()`, `HUF_setMaxHeight()`, `HUF_buildCTableFromTree()`, `HUF_buildCTable_wksp()`; stream encoder types/functions `HUF_CStream_t`, `HUF_addBits()`, `HUF_flushBits()`, `HUF_compress1X_usingCTable_internal_body()`, `HUF_compress4X_usingCTable_internal()`; top-level orchestration in `HUF_compress_internal()`.
- Dependencies: `zstd_deps.h`, `compiler.h`, `bitstream.h`, `hist.h`, `fse.h`, `huf.h`, `error_private.h`, `bits.h`.
- Integration role: primary literals Huffman compressor for zstd. It layers histogramming, canonical tree derivation, FSE-compressed table headers, and single-/four-stream payload encoders. It also owns repeat-table reuse heuristics for better block-to-block performance.
- Risks: many paths return `0` for intentionally skipped/incompressible output rather than error; callers must interpret that correctly. Workspace sizes and alignment are critical. The custom `HUF_CStream_t` bit layout differs from generic `BIT_CStream_t`, so mixing abstractions would be unsafe. `HUF_setMaxHeight()` is subtle canonical-tree repair logic and a likely hotspot for correctness regressions.
- Study notes: this file is the clearest view of how zstd compresses literal Huffman tables: build canonical code lengths from counts, optionally compress those code lengths with FSE, then encode payload with aggressive unrolling and split bit containers for ILP.
