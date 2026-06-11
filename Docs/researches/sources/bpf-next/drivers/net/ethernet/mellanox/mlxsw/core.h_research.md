# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.h

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core.h`
- Purpose: public core header defining mlxsw’s main contracts for bus backends, chip drivers, register access, traps/listeners, port objects, resources, config profiles, and linecard/environment helpers.
- Important symbols: `struct mlxsw_driver` is the chip-family vtable; `struct mlxsw_bus` is the transport/backend vtable; `struct mlxsw_config_profile` describes requested resource/profile knobs; `struct mlxsw_listener` and helper macros (`MLXSW_RXL`, `MLXSW_EVENTL`, `MLXSW_CORE_EVENTL`) define trap/event registrations.
- Configuration surface: bus feature flags `MLXSW_BUS_F_TXRX` and `MLXSW_BUS_F_RESET` gate major behavior; `MLXSW_CORE_RES_VALID/GET` wrap queried resource access; `mlxsw_skb_cb()` overlays driver metadata on `skb->cb`.
- Dependencies visible here: kernel device/netdev/devlink/workqueue types, mlxsw register/command/resource definitions, and `mlxfw` firmware flashing hooks.
- Integration role: every other mlxsw source file uses this header to talk to the core; it is effectively the internal ABI between the common core and per-ASIC/per-bus implementations.
- Risks: many driver callbacks are optional, so callers must tolerate `-EOPNOTSUPP`; `struct mlxsw_skb_cb` must stay within `skb->cb`; config-profile fields are numerous and partly “used_*”-guarded, so mismatched interpretation can silently change hardware programming.
- Study notes: start with `struct mlxsw_driver` and `struct mlxsw_bus`, then the listener macros, then the resource/profile helpers; that gives the quickest map of who calls whom.
