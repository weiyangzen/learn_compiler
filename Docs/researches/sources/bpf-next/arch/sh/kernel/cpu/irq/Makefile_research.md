# Research: sources/bpf-next/arch/sh/kernel/cpu/irq/Makefile

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/irq/Makefile`
Build selection for CPU IRQ backends: always `imask.o`, optionally `ipr.o` when `CONFIG_CPU_HAS_IPR_IRQ`. It encodes the two low-level interrupt-controller models supported by this subset.
