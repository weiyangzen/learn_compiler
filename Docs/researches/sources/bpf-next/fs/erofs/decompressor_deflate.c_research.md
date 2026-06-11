# Research: sources/bpf-next/fs/erofs/decompressor_deflate.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/decompressor_deflate.c`
- Purpose: software DEFLATE decompression backend with a pool of reusable zlib streams.
- Important symbols: `struct z_erofs_deflate`, global stream list/counters, `z_erofs_load_deflate_config()`, `__z_erofs_deflate_decompress()`, and exported `z_erofs_deflate_decomp`.
- Dependencies/integration: allocates `zlib_inflate` workspaces lazily on first config load; can delegate to crypto acceleration first when full decoding is requested.
- Risks: stream pool is global and waitqueue-backed; mis-sizing or depletion causes contention. The code notes in-kernel zlib cannot customize `windowbits`, so on-disk config validation is stricter than actual runtime configurability.
- Study notes: unlike LZ4, DEFLATE requires `fillgaps = true` because it cannot target sparse/NULL output pages.
