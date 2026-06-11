# Research: sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/irq.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/fuloong-2e/irq.c`
Purpose: Fuloong-2E first-level IRQ routing. `mach_irq_dispatch()` maps CPU pending bits to timer, perf overflow ignore, i8259, or Bonito handlers; `mach_init_irq()` sets trigger modes, initializes CPU/i8259/Bonito controllers, and installs cascade IRQs on IP2/IP5. Study note: unlike common code, this file defines the board’s pending-bit topology.
