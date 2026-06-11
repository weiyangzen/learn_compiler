# Research: sources/bpf-next/crypto/lz4hc.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/lz4hc.c`
Purpose: high-compression LZ4HC `scomp` provider. Important symbols: same structure as `lz4.c`, but compression uses `LZ4_compress_HC(..., LZ4HC_DEFAULT_CLEVEL, ctx)` and allocates `LZ4HC_MEM_COMPRESS`. Dependencies/integration role: same `scomp` framework, registered as `"lz4hc"`. Risks/study notes: API surface is minimal; behavior differences are entirely delegated to the library compressor and context size.
