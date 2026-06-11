# Research: sources/bpf-next/kernel/sched/ext_idle.h

Source group: `group-003933-1be54b3e3075`
Grouped report: `Docs/researches/groups/group-003933-1be54b3e3075_research.md`

## `sources/bpf-next/kernel/sched/ext_idle.h`
- Purpose: declaration header for the idle-selection subsystem implemented in `ext_idle.c`.
- Important symbols:
  - Exported BTF id sets: `scx_kfunc_ids_idle`, `scx_kfunc_ids_select_cpu`.
  - Initialization/control hooks: `scx_idle_update_selcpu_topology()`, `scx_idle_init_masks()`, `scx_idle_enable()`, `scx_idle_disable()`, `scx_idle_init()`.
  - Default selector: `scx_select_cpu_dfl()`.
- Dependencies/integration: forward-declares `struct sched_ext_ops`; expects scheduler core code to call these during SCX enable/init and CPU-selection setup.
- Risks: header is small, but it exposes a split between internal runtime control and exported BPF kfunc metadata; callers must initialize masks and register kfuncs before relying on default selection helpers.
- Study notes: use this as the map of what `ext_idle.c` contributes to the wider sched_ext subsystem.
