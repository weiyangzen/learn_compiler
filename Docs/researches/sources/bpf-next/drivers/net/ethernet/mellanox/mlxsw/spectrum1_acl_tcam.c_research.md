# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_acl_tcam.c

Source group: `group-002579-c632a42c5481`
Grouped report: `Docs/researches/groups/group-002579-c632a42c5481_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum1_acl_tcam.c`
- Purpose: Spectrum-1 ACL TCAM backend built on the compact TCAM (`ctcam`) layer, with a synthetic catchall rule per region and hardware activity reads via `PTCE2`.
- Important symbols:
  - Private wrappers `mlxsw_sp1_acl_tcam_region/chunk/entry` embed `mlxsw_sp_acl_ctcam_*` objects.
  - `mlxsw_sp1_acl_ctcam_region_ops` provides no-op `entry_insert/remove`, indicating Spectrum-1 does not need per-entry ERP-mask style bookkeeping here.
  - `mlxsw_sp1_acl_ctcam_region_catchall_add()` creates a lowest-priority continue rule so the region always has a fallback entry.
  - `mlxsw_sp1_acl_tcam_entry_action_replace()` returns `-EOPNOTSUPP`; action changes apparently require delete/re-add at higher layers.
  - Activity is fetched by querying `PTCE2` with clear-on-read semantics using the entry offset.
- Dependencies: common ACL rule builder APIs (`mlxsw_sp_acl_rulei_*`), compact TCAM helpers from `spectrum_acl_tcam.h`, and register access via `reg.h`.
- Integration role: plugged into `mlxsw_sp1_init()` through `mlxsw_sp1_acl_tcam_ops`, supplying region/chunk/entry lifecycle for Spectrum-1 ACL offload.
- Risks:
  - Catchall rule is mandatory region scaffolding; failures there abort region init.
  - Clear-on-read activity queries can consume hardware state, so polling behavior matters to higher layers.
  - Unsupported action replacement may impose more disruptive rule update flows than newer ASIC backends.
- Study notes: compared with Spectrum-2, this backend is much simpler: no A-TCAM region manager, no ERP mask management, and no action-block activity probing.
