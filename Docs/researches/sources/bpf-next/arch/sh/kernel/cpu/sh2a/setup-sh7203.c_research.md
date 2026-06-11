# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7203.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7203.c`
Shared setup for SH7203 and SH7263: INTC definitions, SCI/CMT/MTU2/RTC platform devices, and early clock ungating through `STBCR3`/`STBCR4`. The vector/priority tables include `#ifdef CONFIG_CPU_SUBTYPE_SH7263` differences for ROMDEC/SDHI/SRC/IEBI, so build configuration materially changes the interrupt map.
