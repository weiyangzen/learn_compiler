# Research: sources/bpf-next/fs/erofs/decompressor_lzma.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/decompressor_lzma.c`
- Purpose: microLZMA decompression backend with reusable decoder states sized to the maximum dictionary seen so far.
- Important symbols: `struct z_erofs_lzma`, stream pool globals, `z_erofs_load_lzma_config()`, `z_erofs_lzma_decompress()`, and `z_erofs_lzma_decomp`.
- Dependencies/integration: uses `xz_dec_microlzma_*` APIs and the generic stream-switch helper from `compress.h`.
- Risks: config loading may grow every stream’s dictionary allocation and temporarily isolates the whole pool under a mutex/spinlock+waitqueue scheme. Large dict sizes are bounded but still memory-heavy.
- Study notes: the backend resets a decoder per request with known input/output sizes; unlike zlib, the decoder state is persistent across requests and resized only when required.
