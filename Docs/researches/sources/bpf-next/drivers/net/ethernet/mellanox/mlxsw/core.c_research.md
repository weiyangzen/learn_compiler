# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.c

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.c`
- Purpose: central mlxsw switch-core implementation. It owns device bring-up/teardown, devlink integration, port objects, trap/listener plumbing, register access, firmware flashing, health reporting, and shared workqueues.
- Important symbols: `struct mlxsw_core` is the main state carrier; `struct mlxsw_core_port` wraps `devlink_port`; `struct mlxsw_reg_trans` models async EMAD transactions; `mlxsw_core_bus_device_register()` / `_unregister()` implement the full init/unwind sequence; `mlxsw_reg_query()` / `mlxsw_reg_write()` choose between command interface and EMAD.
- EMAD path: the file defines EMAD Ethernet/TLV layout with `MLXSW_ITEM*` accessors, builds requests in `mlxsw_emad_construct()`, tracks transactions by TID in `mlxsw_core->emad.trans_list`, retries on timeout / busy / receipt-ack, and copies error string TLVs into `trans->emad_err_string` for tracing.
- Devlink integration: `mlxsw_devlink_ops` exposes reload, shared-buffer, trap, flash-update, and info callbacks. Port occupancy is exported as a devlink resource, firmware load policy is a driverinit devlink param, and fatal FW events are surfaced through a health reporter.
- Dependencies visible here: Linux networking/devlink/workqueue/RCU APIs; mlxsw register and command helpers from `reg.h` / `cmd.h`; firmware flashing via `mlxfw`; subcomponents such as linecards, hwmon, thermal, traps, and environment handling.
- Integration role: this is the glue layer between a bus implementation (`struct mlxsw_bus`), a chip-family driver (`struct mlxsw_driver`), and higher-level kernel control planes (`devlink`, netdev, ethtool-adjacent subsystems).
- Risks: cleanup ordering is intricate and reload-aware; listener and EMAD transaction lists mix RCU, spinlocks, mutexes, and workqueues; EMAD TLV parsing reuses `skb->cb`, so layout assumptions are tight; LAG mapping indexing depends on queried resources being valid and correctly sized.
- Study notes: follow `__mlxsw_core_bus_device_register()` top-to-bottom and its error labels; then compare `mlxsw_core_reg_access_cmd()` versus `mlxsw_core_reg_access_emad()`; finally trace trap registration and RX dispatch through `mlxsw_core_skb_receive()`.
