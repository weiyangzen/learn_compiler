# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.h

Source group: `group-002582-afbff488c002`
Grouped report: `Docs/researches/groups/group-002582-afbff488c002_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_mr.h`
- Purpose: public API and backend contract for multicast routing.
- Important symbols: `enum mlxsw_sp_mr_route_action`, `struct mlxsw_sp_mr_route_key`, `struct mlxsw_sp_mr_route_info`, `struct mlxsw_sp_mr_route_params`, and `struct mlxsw_sp_mr_ops`.
- Configuration: backends must support create/update/stats/action change/MTU update/iRIF update/eRIF add-del/destroy plus global init/fini; route priority is passed in `mlxsw_sp_mr_route_params`.
- Dependencies: Linux mroute headers, Spectrum router and core headers.
- Integration role: allows one generic MR core to target different hardware programming strategies.
- Risks: API mixes create-time `priv` storage and per-route `route_priv`; backend implementers must respect ownership and update ordering assumed by `spectrum_mr.c`.
- Study notes: read this header together with `spectrum_mr.c` and `spectrum_mr_tcam.c`; it defines the exact boundary between policy and hardware encoding.
