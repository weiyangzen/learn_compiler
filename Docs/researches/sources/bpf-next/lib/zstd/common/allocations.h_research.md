# Research: sources/bpf-next/lib/zstd/common/allocations.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/allocations.h`
- Small allocation shim for zstd that routes through `ZSTD_customMem` when present, otherwise through dependency-layer malloc/calloc/free.
- Key symbols are `ZSTD_customMalloc()`, `ZSTD_customCalloc()`, and `ZSTD_customFree()`; it depends on `zstd_deps.h`, `compiler.h`, and `<linux/zstd.h>`.
- Risk is low, but `ZSTD_customCalloc()` assumes a custom allocator plus `memset` is acceptable behavior, which matters for workspace initialization semantics.
