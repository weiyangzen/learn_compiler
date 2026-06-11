# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_erp.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_erp.c`
- Purpose: manages eRP masks, eRP tables, master masks, mask deduplication, mask deltas, Bloom-filter coordination, and region rehash hints for A-TCAM regions.
- Important symbols: `struct mlxsw_sp_acl_erp_core` owns global ERP resources; `struct mlxsw_sp_acl_erp_table` is the per-region state machine; `erp_no_mask_ops`/`erp_single_mask_ops`/`erp_two_masks_ops`/`erp_multiple_masks_ops` encode transitions between master-mask-only mode and full eRP-table mode; `objagg` deduplicates `mlxsw_sp_acl_erp_key` roots and optional `mlxsw_sp_acl_erp_delta`.
- Dependencies/integration: tightly coupled to A-TCAM regions, Bloom filters, and hardware `PERCR`/`PERPT`/`PERERP` registers; uses `gen_pool` for ERP table space and `objagg` for root/delta sharing; rehash hints are exported back to A-TCAM/TCAM migration logic.
- Risks: the transition logic is subtle, especially around the second mask, C-TCAM-only masks, delta introduction/removal, and rollback on partial failures; delta support only accepts a very constrained “up to 8 consecutive added bits” difference, so unsupported mask relationships fail aggregation; many paths update both software counts/bitmaps and hardware tables, so cleanup ordering is easy to get wrong.
- Study notes: read this as a state machine, not a bag of helpers. The key ideas are: first A-TCAM mask can live in the region master mask; more masks, C-TCAM masks, or deltas force use of an eRP table; Bloom-filter population tracks only when the table is actually in use.
