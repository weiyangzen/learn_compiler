# Research: sources/bpf-next/arch/arm/mach-shmobile/suspend.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-shmobile/suspend.c`
Generic SH-Mobile suspend ops: enable CPU idle polling around suspend, use `cpu_do_idle()` for default `PM_SUSPEND_MEM`, and register the ops. It is intentionally minimal infrastructure that later platform code may override by mutating `shmobile_suspend_ops.enter`.
