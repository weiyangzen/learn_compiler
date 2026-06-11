# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecard_dev.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_linecard_dev.c`
- Purpose: exposes a provisioned line card as an `auxiliary_device`, then binds an auxiliary driver that creates a nested `devlink` instance for per-linecard info and firmware flashing.
- Important symbols: `struct mlxsw_linecard_bdev` ties together the auxiliary device, parent `mlxsw_linecard`, and allocated `mlxsw_linecard_dev`; `mlxsw_linecard_bdev_add()/del()` manage the lifetime; `mlxsw_linecard_bdev_probe()/remove()` allocate and free the nested `devlink`.
- Dependencies: Linux `auxiliary_bus`, `ida`, `devlink`, and `core.h`. Calls back into linecard core through `mlxsw_linecard_devlink_info_get()` and `mlxsw_linecard_flash_update()`.
- Integration role: this is the bridge between generic linecard state in `core_linecards.c` and user-facing devlink operations. `mlxsw_linecard_driver_register()` registers a global auxiliary driver, while individual linecards are instantiated dynamically by `mlxsw_linecard_bdev_add()`.
- Risks: `devlink_register(devlink)` return value is ignored in probe, so a registration failure path is not handled here. Lifetime is split across auxiliary release and devlink remove, so ordering assumptions must stay aligned.
- Study notes: only provisioned line cards get an auxiliary device; unprovisioned ones intentionally have no nested devlink surface.
