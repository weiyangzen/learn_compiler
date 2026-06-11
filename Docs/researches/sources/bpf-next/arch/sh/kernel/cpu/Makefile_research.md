# Research: sources/bpf-next/arch/sh/kernel/cpu/Makefile

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/Makefile`
CPU-backend build map: picks SH2/SH2A/SH3/SH4 subdirs, adds SH4A and SH-Mobile family extras, and always builds common CPU support objects (`irq/`, `init.o`, `clock.o`, `fpu.o`, `pfc.o`, `proc.o`). This file shows the architecture layering between generic CPU code and family-specific backends.
