# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_atcam.c

Source group: `group-002580-b6d589bc1cee`
Grouped report: `Docs/researches/groups/group-002580-b6d589bc1cee_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_atcam.c`
- Purpose: adaptive-TCAM backend for regions that can store rules either in A-TCAM or spill them into C-TCAM. It also manages large-key IDs for 12KB regions.
- Important symbols: region-type-specific `mlxsw_sp_acl_atcam_region_ops`; `mlxsw_sp_acl_atcam_lkey_id` for shared large-key IDs; `__mlxsw_sp_acl_atcam_entry_add()` encodes the key, acquires an ERP mask and delta info, inserts into `entries_ht`, updates Bloom filter state, and writes `PTCE3`; public add/delete/action-replace switch between A-TCAM and C-TCAM via `mlxsw_sp_acl_atcam_is_centry()`.
- Dependencies/integration: depends on AFK encoding, ERP mask/delta services from `spectrum_acl_erp.c`, Bloom filter programming from `spectrum_acl_bloom_filter.c`, and C-TCAM fallback from `spectrum_acl_ctcam.c`.
- Risks: fallback-to-C-TCAM is broad: duplicate-key or capacity-related A-TCAM failures both spill if C-TCAM accepts them; `region_associate()` hardcodes a 3x mapping (`region_id * 3`) under the assumption of 12 key blocks; large-key refcount correctness is critical because `PTCE3` writes encode “shared large key” state from `refcnt`.
- Study notes: the core flow is “encode key/mask -> choose ERP root/delta -> clear delta bits from key -> try A-TCAM -> spill to C-TCAM if needed”. The delta-clearing step is central to deduplicating equivalent A-TCAM entries.
