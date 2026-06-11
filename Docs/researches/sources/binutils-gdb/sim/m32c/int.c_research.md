# Research: sources/binutils-gdb/sim/m32c/int.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/int.c`
Implements M32C interrupt entry sequencing. `trigger_interrupt` pushes PC/flags onto the current stack in A16 vs A24 layouts, clears interrupt/decimal flags, optionally clears user mode, and loads the vector from memory; the public wrappers choose fixed, `INTB`-based, or peripheral-vector entry and handle peripheral priority/IR clearing. It depends on register and memory helpers from `cpu.h`/`mem.h`. Study note: this file is the concrete model for stack frame shape on interrupt entry, which matters when validating exception-return behavior.
