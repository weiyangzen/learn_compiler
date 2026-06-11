# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/hw_table.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/hw_table.c`
Purpose: hardware-side SF ID allocator and recycler. It maps user/controller-specific SF numbers to hardware function IDs, issues FW allocate/deallocate commands, tracks pending deletes, and exposes devlink resource accounting.

Important symbols/configuration: `mlx5_sf_hw_table` contains two controller domains (`LOCAL` and `EXTERNAL`), each with `mlx5_sf_hw` entries storing `usr_sfnum`, `allocated`, `pending_delete`; `mlx5_sf_sw_to_hw_id()` converts software slot to hardware function ID using per-controller base ID.

Dependencies/integration: uses SF command wrappers, VHCA state queries/events, devlink resources, eswitch helper `mlx5_esw_sf_max_hpf_functions()`, and parent `priv.sf_hw_table`.

Risks: deferred delete relies on a later VHCA event reaching `ALLOCATED`; if events are missed, `mlx5_sf_hw_table_destroy()` force-deallocates remaining SFs; uniqueness is only per-controller table; allocation failure after `ALLOC_SF` is carefully unwound with `DEALLOC_SF`.

Study notes: external-controller SFs are additionally armed for VHCA events at allocation time because the manager must observe their state changes asynchronously.
