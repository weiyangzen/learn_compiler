# Research: sources/bpf-next/lib/zstd/common/zstd_internal.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/zstd_internal.h`
- Purpose: shared internal definitions for compression/decompression/dict-building, including constants, normalization tables, small copy primitives, workspace heuristics, and selected private declarations.
- Important symbols/configuration: aliases `ZSTD_isError`, `FSE_isError`, `HUF_isError`; constants for frame/block format (`ZSTD_FRAMEIDSIZE`, `ZSTD_BLOCKHEADERSIZE`, `ZSTD_MAX_HUF_HEADER_SIZE`, `ZSTD_MAX_FSE_HEADERS_SIZE`); default FSE norm tables (`LL_defaultNorm`, `ML_defaultNorm`, `OF_defaultNorm`); copy helpers `ZSTD_copy8`, `ZSTD_copy16`, `ZSTD_wildcopy`, `ZSTD_limitCopy`; workspace heuristics `ZSTD_WORKSPACETOOLARGE_*`; `ZSTD_cpuSupportsBmi2()`.
- Dependencies: broad internal surface including `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`, `<linux/zstd.h>`, `fse.h`, `huf.h`, and `<linux/xxhash.h>`.
- Integration role: the cross-cutting internal contract that keeps compressor and decompressor logic consistent on table sizes, sequence encoding parameters, and low-level copy semantics.
- Risks: many constants are format-defining; changing them impacts compatibility or table sizing. `ZSTD_wildcopy()` intentionally overreads/overwrites up to `WILDCOPY_OVERLENGTH`, so callers must satisfy its overlap and slack preconditions.
- Study notes: this is the best file for understanding how FSE/HUF parameters fit into the larger zstd frame/block pipeline. The default norm arrays tie directly to sequence coding tables.
