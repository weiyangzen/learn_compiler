# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.c

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.c`
- Purpose: implements Spectrum devlink trap registration, trap-group/policer management, listener registration, and packet receive handlers for drops, exceptions, protocol control packets, and sampling.
- Important symbols: `mlxsw_sp_trap_policer_item`, `mlxsw_sp_trap_group_item`, `mlxsw_sp_trap_item`; listener callbacks such as `mlxsw_sp_rx_drop_listener()`, `mlxsw_sp_rx_no_mark_listener()`, and sampling handlers; large static trap/group/policer tables built with macros like `MLXSW_SP_TRAP_*` and `MLXSW_SP_RXL_*`.
- Dependencies: devlink trap API, `mlxsw_core` listener/trap machinery, register programming (`qpcr`, `htgt`), psample, ACL cookie lookup, PTP receive path, and sampling configuration lookups.
- Integration role: bridges hardware trap IDs and mirror reasons to Linux devlink traps and listeners. Also exposes trap action/group/policer callbacks used by core/devlink operations and provides ASIC-specific trap extensions for Spectrum-1 vs Spectrum-2.
- Risks: registration/unregistration paths assume listener arrays are sparse-but-ordered; partial registration failure in `mlxsw_sp_trap_init()` does not unwind already-registered listeners in this function, so caller expectations matter. Policer/group binding logic depends on runtime allocation of hardware policer IDs and fixed-policer constraints.
- Study notes: read the macro-expanded tables as data, not code. The most useful navigation path is trap item -> listener callback -> register group/policer init path.
