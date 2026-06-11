# Research: sources/bpf-next/net/devlink/trap.c

Source group: `group-004056-bdf442530cd7`
Grouped report: `Docs/researches/groups/group-004056-bdf442530cd7_research.md`

## `sources/bpf-next/net/devlink/trap.c`
- Purpose: core devlink trap subsystem for packet traps, trap groups, and trap policers; handles registration, netlink get/set/dump, notifications, per-CPU stats, and runtime reporting.
- Important symbols: `devlink_trap_item`, `devlink_trap_group_item`, `devlink_trap_policer_item`; `devlink_nl_trap*_fill/get/set*`; `devl_traps_register/unregister`, `devl_trap_groups_register/unregister`, `devl_trap_policers_register/unregister`; `devlink_trap_report`.
- Dependencies/integration: relies heavily on `devlink->ops` callbacks (`trap_init`, `trap_action_set`, `trap_group_set`, `trap_policer_set`, counter getters, etc.), generic netlink helpers, per-CPU stats APIs, RCU grace period on trap unregister, and tracepoint `trace_devlink_trap_report`.
- Configuration/data role: embeds generic trap/group tables (`devlink_trap_generic[]`, `devlink_trap_group_generic[]`) that validate ID/name/type consistency for generic ABI-visible traps.
- Risks/study notes: trap actions are mutable only for drop traps; group action fallback iterates per trap and has no rollback on mid-sequence failure; trap unregister disables all traps then waits with `synchronize_rcu()` to avoid in-flight packets; group registration must precede trap registration, and policers must exist before groups linking to them.
