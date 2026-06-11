# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2/ex.S

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2/ex.S`
Builds the SH-2 exception vector table and trampoline. Every hardware vector branches through a tiny stub that pushes `r1`, loads the exception number, and jumps to `exception_handler`; `vbr_base` is then a 256-entry table of those stub addresses.
