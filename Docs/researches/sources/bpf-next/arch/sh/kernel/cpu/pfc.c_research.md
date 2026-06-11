# Research: sources/bpf-next/arch/sh/kernel/cpu/pfc.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/pfc.c`
Minimal PFC registration glue. `sh_pfc_register()` populates one static `platform_device` with a name and resource table and registers it, so family-specific pinmux files only need to supply MMIO resources and a device name.
