# Research: sources/bpf-next/arch/sh/boards/Makefile

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/Makefile`
Maps board config symbols to board object files and mach subdirectories. It conditionally includes standalone board files plus larger mach folders like `mach-se/`, `mach-dreamcast/`, and `mach-rsk/`. Integration role is straightforward board build selection.
