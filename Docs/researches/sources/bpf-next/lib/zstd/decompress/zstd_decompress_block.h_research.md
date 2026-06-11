# Research: sources/bpf-next/lib/zstd/decompress/zstd_decompress_block.h

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/lib/zstd/decompress/zstd_decompress_block.h`
- Purpose: internal interface for block decompression support code.
- Important symbols: `streaming_operation` tells literal-buffer allocation whether output can overlap future window history; `ZSTD_decompressBlock_internal()` exposes the main internal block decoder; `ZSTD_buildFSETable()` exposes table construction; `ZSTD_decompressBlock_deprecated()` avoids deprecation warnings when calling the legacy symbol.
- Dependencies: includes public-ish zstd types from `<linux/zstd.h>` and internal block / sequence types from `zstd_internal.h` and `zstd_decompress_internal.h`.
- Integration role: boundary between generic decompression code and the block decoder implementation in `zstd_decompress_block.c`.
- Risks: comments explicitly say `ZSTD_buildFSETable()` must be called only with validated parameters and aligned workspace, so callers own precondition enforcement.
- Study notes: this header is small but useful for understanding which block-decoder entry points are intended to be shared across the decompression subsystem.
