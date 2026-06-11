# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.c

Source group: `group-002573-6cb0461dc2ae`
Grouped report: `Docs/researches/groups/group-002573-6cb0461dc2ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.c`
- Purpose: caches GVMI lookups for HWS vports.
- Important symbols: `mlx5hws_vport_init_vports()` initializes the xarray and preloads eswitch-manager/uplink identities; `mlx5hws_vport_get_gvmi()` returns cached or dynamically queried GVMI; `hws_vport_add_gvmi()` inserts newly queried entries.
- Dependencies: eswitch-manager capability, `mlx5hws_cmd_query_gvmi()`, xarray APIs.
- Integration role: provides per-vport VHCA identity needed when steering to vports or programming per-vport resources.
- Risks: only valid for eswitch-manager contexts; dynamic insertion retries on `-EBUSY` via a reload loop but otherwise returns generic `-EINVAL` on query failure.
- Study notes: manager and uplink are special-cased and never stored in the xarray.
