# Research: sources/bpf-next/lib/zstd/common/huf.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/huf.h`
- Purpose: public/internal header for Huffman coding in zstd, including compression/decompression APIs, flags, workspace sizes, static table allocation macros, and table serialization/deserialization entrypoints.
- Important symbols/configuration: `HUF_BLOCKSIZE_MAX`, `HUF_TABLELOG_MAX`, `HUF_TABLELOG_DEFAULT`, `HUF_SYMBOLVALUE_MAX`; flags enum `HUF_flags_e` controls BMI2 use, optimal depth probing, repeat-table preference, incompressibility sampling, asm disable, and fast-decoder disable; `HUF_repeat` manages table reuse.
- Dependencies: `zstd_deps.h`, `mem.h`, and `fse.h` with `FSE_STATIC_LINKING_ONLY` because HUF table headers/stats are compressed using FSE infrastructure.
- Integration role: the main Huffman contract used by zstd literals compression/decompression. It bridges raw symbol histograms, canonical Huffman tables, FSE-compressed table descriptions, and multiple stream decoder/encoder variants.
- Risks: workspace contracts are large and exact; several APIs require 4-byte alignment. Build-time knobs like `HUF_FORCE_DECOMPRESS_X1/X2` or flag combinations materially change decoder selection and performance. Static table macros encode specific initial header words, so callers must use the right variant.
- Study notes: `HUF_readStats_wksp()` sizes itself from `FSE_DECOMPRESS_WKSP_SIZE_*`, showing that Huffman tree headers are decoded through FSE machinery. `HUF_selectDecoder()` is the public heuristic hook for picking X1 vs X2 decode shapes.
