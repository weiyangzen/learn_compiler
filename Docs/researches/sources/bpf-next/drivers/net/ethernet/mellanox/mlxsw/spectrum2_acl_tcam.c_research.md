# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_acl_tcam.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum2_acl_tcam.c`
- Purpose: Spectrum-2+ ACL TCAM backend using the advanced TCAM (`atcam`) layer, default action-set reservation in KVDL, ERP mask management, and action-block-based activity queries.
- Important symbols/configuration:
  - `struct mlxsw_sp2_acl_tcam` owns an `atcam` instance plus reserved KVDL action-set space (`kvdl_index`, `kvdl_count`).
  - `mlxsw_sp2_acl_tcam_init()` reserves KVDL `ACTSET` entries, builds a default “continue” flex action block, programs `PEFA` for each host-visible region, and sets `PGCR` to the default-action base.
  - Region wrapper `mlxsw_sp2_acl_tcam_region` delegates to `mlxsw_sp_acl_atcam_region_*`.
  - `mlxsw_sp2_acl_ctcam_region_entry_insert/remove()` acquire and release ERP masks per entry via `mlxsw_sp_acl_erp_mask_get/put`.
  - Entry activity uses `mlxsw_afa_block_activity_get()` rather than direct TCAM register reads.
- Dependencies: `spectrum_acl_tcam.h` A-TCAM/compact-TCAM glue, flex action infrastructure (`core_acl_flex_actions.h`), KVDL allocator, and PEFA/PGCR registers.
- Integration role: selected for Spectrum-2 and newer init paths, giving newer ASICs richer TCAM region management, mask sharing, rehash hints, and in-place action replacement.
- Risks:
  - Default-action KVDL reservation size depends on either `_tcam->max_regions` or `ACL_MAX_DEFAULT_ACTIONS`; mismatch with hardware expectations would affect hidden/internal regions.
  - Init has several hardware-programming steps before `atcam` init completes, so unwind correctness matters.
  - Activity reporting depends on action blocks; stale or replaced `act_block` pointers would break stats/activity semantics.
- Study notes:
  - This backend is substantially more stateful than Spectrum-1: KVDL-resident default actions, ERP mask interning, rehash hints, and action replacement support are the key upgrades.
