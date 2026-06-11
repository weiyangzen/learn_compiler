# Research: sources/bpf-next/drivers/block/zram/backend_zstd.c

Source group: `group-001070-f6bc5fc3ca24`
Grouped report: `Docs/researches/groups/group-001070-f6bc5fc3ca24_research.md`

## `sources/bpf-next/drivers/block/zram/backend_zstd.c`
Purpose: zcomp backend for Zstandard, including optional dictionary-based compression/decompression with custom allocators. Important symbols: `struct zstd_ctx`, `struct zstd_params`, custom alloc/free hooks, `zstd_setup_params()` building `cdict`/`ddict` and cached compression parameters, `zstd_create()` choosing embedded workspaces vs advanced contexts, and `backend_zstd` named `"zstd"`. Dependencies/integration: depends on kernel zstd APIs and uses `params->drv_data` heavily to store backend-private immutable shared state.

Risks/study notes: creation path is more complex than other backends because it supports two execution models; note the special cleanup comments around `cctx_mem`/`dctx_mem` versus separately allocated contexts. `zstd_create()` calls `zstd_release_params(params)` on error before `zstd_destroy()`, so parameter lifetime must remain carefully paired with `zcomp_destroy()`. As in other backends, many failures are flattened to `-EINVAL`, hiding exact zstd status.
