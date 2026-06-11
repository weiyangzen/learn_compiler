# Research: sources/bpf-next/drivers/opp/debugfs.c

Source group: `group-002941-230897087934`
Grouped report: `Docs/researches/groups/group-002941-230897087934_research.md`

## `sources/bpf-next/drivers/opp/debugfs.c`
Purpose: exports OPP tables and OPP entries into debugfs under `/sys/kernel/debug/opp`.

Important symbols/configuration:
- `rootdir` is created by `core_initcall(opp_debug_init)`.
- `opp_debug_register()` creates either a real directory for the first device sharing a table or a symlink for later sharers.
- `opp_debug_create_one()` creates per-OPP directories with flags and attributes:
  - availability/dynamic/turbo/suspend
  - level and clock latency
  - OF node name
  - clock rates, supply voltages/currents/power, and interconnect bandwidth
- `opp_debug_unregister()` and `opp_migrate_dentry()` handle device removal while preserving a real backing dentry for shared tables.

Dependencies:
- `debugfs`, OF node naming (`of_node_full_name()`), interconnect path naming (`icc_get_name()`), OPP core structures.

Integration role:
- Pure observability layer for live OPP state; called from core add/remove paths (`opp_debug_register`, `opp_debug_create_one`, `opp_debug_remove_one`, `opp_debug_unregister`).

Risks:
- Naming for multi-clock or zero-rate OPPs falls back to `_get_opp_count(opp_table)`, which is stateful and can be less stable than rate-based naming.
- Shared-table dentry migration is subtle; it depends on `dev_list` remaining valid and uses `debugfs_change_name()` on the old real dentry.
- Stores `opp->of_name = of_node_full_name(opp->np)` and exposes it directly; lifetime assumptions depend on OF node persistence.

Study notes:
- Use this file to understand what runtime OPP state the subsystem considers important enough to expose.
- The shared-table symlink/directory split mirrors `opp_table->dev_list` ownership in `core.c`.
