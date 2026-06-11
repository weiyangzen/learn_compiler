# Research: sources/bpf-next/arch/sh/kernel/cpu/irq/imask.c

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/irq/imask.c`
Implements an interrupt controller abstraction using the SR.IMASK priority field only. `make_imask_irq()` installs `imask_irq_chip`; mask/unmask operations update a bitmap of enabled IRQ levels and rewrite SR via inline asm, with a documented limitation that level 15 will not work.
