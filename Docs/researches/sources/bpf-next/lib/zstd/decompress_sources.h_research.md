# Research: sources/bpf-next/lib/zstd/decompress_sources.h

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/decompress_sources.h`
- Purpose: single-translation-unit aggregator for the kernel decompressor implementation.
- Important symbols/configuration: sets `#define ZSTD_DISABLE_ASM 1` before including all required `.c` files, explicitly disabling the asm Huffman path for this build mode.
- Dependencies: textual-includes common zstd support, decompression implementation files, and `zstd_decompress_module.c`.
- Integration role: used by `lib/decompress_unzstd.c` so early kernel decompression can embed all needed sources without separate linkage.
- Risks: textual inclusion means macro environment and symbol visibility are shared across all included sources; `ZSTD_DISABLE_ASM` changes code generation and performance characteristics.
- Study notes: this file explains why some decompression code is written to tolerate inclusion into a monolithic TU rather than only normal object-file builds.
