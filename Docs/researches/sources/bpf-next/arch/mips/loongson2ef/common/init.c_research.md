# Research: sources/bpf-next/arch/mips/loongson2ef/common/init.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/init.c`
Purpose: early platform bring-up for Loongson2EF common code. `prom_init()` wires firmware command line, machine type, environment, I/O base mapping, memory discovery, UART setup, and installs an NMI vector via `mips_nmi_setup()`, with optional address-window config `ioremap`. Integration role is the architecture entry point before board-specific code; risk is heavy dependence on ordering of early init side effects.
