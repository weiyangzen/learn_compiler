# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.h

Source group: `group-002584-14a9fc0c461c`
Grouped report: `Docs/researches/groups/group-002584-14a9fc0c461c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.h`
- Purpose: declares trap subsystem storage and ASIC hook points.
- Important symbols: `struct mlxsw_sp_trap` owns dynamic arrays of registered policers/groups/traps, the thin-policer hardware ID, and the policer-usage bitmap; `struct mlxsw_sp_trap_ops` provides ASIC-specific group/trap table extension callbacks.
- Dependencies: devlink, list support, opaque trap item/group/policer structs defined privately in the `.c` file.
- Integration role: lets per-ASIC code select `mlxsw_sp1_trap_ops` or `mlxsw_sp2_trap_ops`, which `spectrum_trap.c` uses to concatenate common and ASIC-specific tables.
- Risks: uses a flexible bitmap tail (`policers_usage[]`), so allocation sizing elsewhere must match `max_policers`.
- Study notes: this file shows the subsystem’s memory layout but not allocation; pair it with `mlxsw_sp_trap_policer_items_arr_init()` and friends.
