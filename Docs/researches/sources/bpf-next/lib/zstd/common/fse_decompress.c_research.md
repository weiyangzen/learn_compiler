# Research: sources/bpf-next/lib/zstd/common/fse_decompress.c

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/fse_decompress.c`
- Purpose: implements FSE decode table construction and block decompression, including workspace-based entrypoints and optional BMI2-specialized dispatch.
- Important symbols/configuration: `FSE_buildDTable_internal()` builds `FSE_DTable` from normalized counts; `FSE_decompress_usingDTable_generic()` runs the dual-state decode loop; `FSE_decompress_wksp_body()` parses the serialized counts via `FSE_readNCount_bmi2()`, allocates the table inside caller workspace, and selects fast vs safe decoding from `FSE_DTableHeader.fastMode`.
- Dependencies: `bitstream.h`, `fse.h`, `error_private.h`, `zstd_deps.h`, `bits.h` (`ZSTD_highbit32`), plus `compiler.h` for force-inline/BMI2 attributes.
- Integration role: this is the concrete implementation behind the decompression-facing APIs declared in `fse.h`. It is also a building block for Huffman metadata decoding because HUF reuses FSE-coded headers elsewhere.
- Risks: workspace sizing/alignment is strict and enforced by macros from `fse.h`; if `cSrcSize` or the serialized normalized counts are wrong, failures surface as corruption or size errors. The hot decode loop relies on static conditions tied to `FSE_MAX_TABLELOG` and bit-container width, so config changes can affect correctness/perf.
- Study notes: there are two symbol spreading paths in `FSE_buildDTable_internal()`; the “no low-prob symbols” path is optimized for branch reduction using an intermediate `spread` buffer and unrolled placement. The decompressor keeps two decode states and emits 4 symbols per main-loop iteration.
