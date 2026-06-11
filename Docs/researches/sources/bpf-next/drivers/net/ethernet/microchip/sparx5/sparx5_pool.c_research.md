# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pool.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_pool.c`
- Purpose: tiny reference-counted pool allocator used for IDs that can be shared by user-visible indices.
- Important symbols: `sparx5_pool_get()` allocates the first free entry; `sparx5_pool_put()` decrements refcount; `sparx5_pool_get_with_idx()` either reuses an entry with matching `idx` or allocates a free one and records that `idx`.
- Dependencies: only `struct sparx5_pool_entry` layout from headers not shown here; no hardware access.
- Integration role: backing allocator for PSFP stream filters, stream gates, and flow meters in `sparx5_psfp.c`.
- Risks: `size` is passed in but ID-to-index conversion does not bounds-check in `pool_put()`; pools are plain static arrays with no visible locking here, so concurrency safety depends on callers.
- Study notes: pool IDs are 1-based externally (`idx_to_id`/`id_to_idx`), which matches PSFP code paths that treat hardware/resource ID 0 specially.
