# Research: sources/bpf-next/fs/btrfs/zstd.c

Source group: `group-003550-f6aaa663d37b`
Grouped report: `Docs/researches/groups/group-003550-f6aaa663d37b_research.md`

## `sources/bpf-next/fs/btrfs/zstd.c`
- Purpose: zstd compression backend with a more elaborate workspace manager than zlib: per-level idle lists, a global LRU, reclaim timer, and bounded reuse across compression levels.
- Important symbols: `zstd_get_btrfs_parameters()`, `struct workspace`, `struct zstd_workspace_manager`, `zstd_alloc_workspace_manager()`, `zstd_get_workspace()`, `zstd_put_workspace()`, `zstd_compress_bio()`, `zstd_decompress_bio()`, `zstd_decompress()`, and `btrfs_zstd_compress`.
- Workspace policy: `zstd_calc_ws_mem_sizes()` precomputes monotonic workspace sizes so higher-level workspaces can safely satisfy lower-level requests; `clip_level()` folds negative fast levels and level 1 into shared sizing buckets; one max-level workspace is effectively protected to preserve forward progress under pressure.
- Dependencies: Linux zstd streaming APIs, timer/waitqueue/list/bitmap primitives, and the same Btrfs bio/folio compression helpers used by other backends.
- Integration role: alternate compression engine plugged into the common Btrfs compression workspace framework, with level-aware caching and reclaim behavior tuned for kernel memory pressure.
- Risks: workspace lifetime is split across idle lists, LRU list, and `req_level` state, so reuse/reclaim bugs would be subtle; failed allocation sleeps waiting for a workspace rather than failing immediately; compression aborts on expansion similarly to zlib; direct decompression zero-fills short output and treats underproduction as `-EIO`.
