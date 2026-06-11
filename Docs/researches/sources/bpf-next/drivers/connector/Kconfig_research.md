# Research: sources/bpf-next/drivers/connector/Kconfig

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/connector/Kconfig`
Kconfig entry point for the generic connector subsystem. It defines `CONNECTOR` as a net-dependent tristate and a built-in-only `PROC_EVENTS` boolean that enables process-event reporting on top of connector; it depends on `NET`, with `PROC_EVENTS` requiring `CONNECTOR=y`. Integration role is feature gating for `cn`, `cn_proc`, and their userspace netlink ABI. Study note: `PROC_EVENTS` cannot be modular because it depends on the core connector being built-in.
