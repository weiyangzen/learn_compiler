# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/watchdog.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/watchdog.h`
Per-CPU-subtype watchdog register address definitions and common `WTCSR_*` bit masks. Compile-time `CONFIG_CPU_SUBTYPE_*` selects different MMIO layouts, so build configuration is part of the ABI here; a wrong subtype means writes hit the wrong registers.
