# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/crypto.c`
- Purpose: manages encryption key objects (DEKs) for crypto offloads, including direct single-object creation and pooled bulk allocation/reuse with deferred `SYNC_CRYPTO`.
- Key symbols: `mlx5_crypto_dek_fill_key()` validates 128/256-bit keys and writes the firmware object layout; `mlx5_crypto_create_dek_bulk()` / `mlx5_crypto_modify_dek_key()` back pooled allocation; `struct mlx5_crypto_dek_pool` tracks bulk lists (`avail`, `partial`, `full`, `sync`, `wait_for_free`, `destroy`) and two work items; `mlx5_crypto_dek_pool_pop()/push()` allocate and free per-key handles while updating `need_sync` and `in_use` bitmaps; `mlx5_crypto_dek_sync_work_fn()` issues `SYNC_CRYPTO` then reclassifies bulks, keeping at most one idle bulk; `mlx5_crypto_dek_init()` enables bulk mode if `log_dek_max_alloc` exists.
- Dependencies/integration/risks: depends on general-object firmware commands, `mlx5e_res.hw_objs.pdn`, crypto capability bits, and background workqueues for sync/destroy. The pool logic is stateful and subtle: `need_sync`/`in_use` encode a four-state lifecycle, sync thresholds are heuristic, and correctness relies on serialized mutation under `pool->lock`.
