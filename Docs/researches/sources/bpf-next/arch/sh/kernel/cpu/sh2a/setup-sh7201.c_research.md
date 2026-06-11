# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7201.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7201.c`
SH7201 platform resource/interrupt setup. It declares a large INTC table, exposes eight SCIFs plus RTC and MTU2 as platform devices, and ungates MTU2 clock in `plat_early_device_setup()` by clearing a bit in `STBCR3`; this file is the authoritative Linux view of SH7201 on-chip device resources.
