# Research: sources/bpf-next/fs/erofs/decompressor_zstd.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/erofs/decompressor_zstd.c`
- Purpose: Zstandard decompression backend with a pool of reusable workspace-bearing stream objects.
- Important symbols: `struct z_erofs_zstd`, `z_erofs_isolate_strms()`, `z_erofs_load_zstd_config()`, `z_erofs_zstd_decompress()`, and `z_erofs_zstd_decomp`.
- Dependencies/integration: uses kernel `zstd_dstream` APIs, resizes all workspaces to the maximum window/dictionary size required by mounted images.
- Risks: resizing drains the whole stream pool and reallocates every workspace; failures leave the pool restored but return `-ENOMEM`. As with DEFLATE, `fillgaps = true` is required.
- Study notes: window log from disk is translated into `dict_size = 1 << (windowlog + 10)` and bounded by `Z_EROFS_ZSTD_MAX_DICT_SIZE`.
