# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.c

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.c`
- Purpose: generic multicast routing control plane for Spectrum, managing multicast tables, VIF/RIF resolution, route lifecycle, action selection, stats polling, and interaction with backend route programming.
- Important symbols: `struct mlxsw_sp_mr`, `struct mlxsw_sp_mr_table`, `struct mlxsw_sp_mr_route`, `mlxsw_sp_mr_route_add/del()`, `mlxsw_sp_mr_vif_add/del()`, `mlxsw_sp_mr_rif_add/del()`, `mlxsw_sp_mr_table_create/destroy/flush()`, and periodic `mlxsw_sp_mr_stats_update()`.
- Route semantics: route action becomes `FORWARD`, `TRAP`, or `TRAP_AND_FORWARD` depending on ingress VIF validity, `(*,G)` ingress-in-egress rule, valid eVIF count, and presence of unresolved-but-existing eVIFs. IPv4 and IPv6 route-key generation and “regular VIF” rules differ.
- Dependencies: Linux multicast cache structs (`mfc_cache`, `mfc6_cache`, `mr_mfc`), RIF abstraction, backend `mlxsw_sp_mr_ops`, `rhashtable` for key lookup, and delayed work for stats refresh.
- Integration role: backend-independent multicast router core; the actual hardware programming is delegated via ops, with `spectrum_mr_tcam.c` being one implementation in this subset.
- Risks: route/VIF update logic has many partial rollback paths; route replacement keeps old `route_priv` while building a new logical route; MTU updates only ever lower `min_mtu` in-place, so recovery upward depends on full route rewrite elsewhere.
- Study notes: understand the two linked-list relationships first: route-to-VIF (`evif_list`, `ivif`) and VIF-to-route (`route_evif_list`, `route_ivif_list`). Most update complexity comes from keeping those live across RIF resolution changes.
