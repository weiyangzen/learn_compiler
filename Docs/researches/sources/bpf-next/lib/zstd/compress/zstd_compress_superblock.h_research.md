# Research: sources/bpf-next/lib/zstd/compress/zstd_compress_superblock.h

Source group: `group-003991-315c808d1294`
Grouped report: `Docs/researches/groups/group-003991-315c808d1294_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_compress_superblock.h`
- Purpose: thin internal interface for superblock compression.
- Important symbols/configuration: `ZSTD_compressSuperBlock()`, documented as the path used when target compressed block sizing is active.
- Dependencies: only includes `<linux/zstd.h>` for `ZSTD_CCtx`.
- Integration role: provides the single entry point higher-level compressor code uses to switch from normal block output to multi-sub-block output.
- Risks: the header is minimal, so most behavioral constraints live in the implementation and in `ZSTD_CCtx` setup.
- Study notes: treat this as a dispatch interface, not a design document; all substantive policy is in `zstd_compress_superblock.c`.
