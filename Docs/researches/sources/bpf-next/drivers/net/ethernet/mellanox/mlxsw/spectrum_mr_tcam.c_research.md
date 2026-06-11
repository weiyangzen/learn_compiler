# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr_tcam.c`
- Purpose: TCAM/AFA-based backend implementing `mlxsw_sp_mr_ops` for multicast routing.
- Important symbols: `struct mlxsw_sp_mr_tcam_route`, eRIF list helpers (`mlxsw_sp_mr_erif_list_*`), AFA block builder `mlxsw_sp_mr_tcam_afa_block_create()`, and ops methods `mlxsw_sp_mr_tcam_route_create/update/destroy/...`.
- Hardware encoding: egress RIF lists are stored in KVDL-backed chained `RIGR2` register entries; actions are compiled into AFA blocks with a counter plus either trap, mcrouter forwarding, or trap-and-forward.
- Dependencies: `mlxsw_sp_kvdl_*`, flow counters, AFA block API, TCAM-specific `mlxsw_sp_mr_tcam_ops` supplied through `mlxsw_sp->mr_tcam_ops`, and `MC_ERIF_LIST_ENTRIES` core resource.
- Integration role: concrete hardware backend used by the generic MR core to realize multicast routes in Spectrum ACL/TCAM machinery.
- Risks: eRIF deletion and full route update rebuild side structures and action blocks eagerly; failures can leave old hardware intact but make resource churn expensive. `route_irif_update()` only accepts TRAP action, reflecting a backend assumption used by upper-layer resolve logic.
- Study notes: the eRIF sublist chain is the core hardware-specific concept here; understand its lifecycle before reading the route update paths.
