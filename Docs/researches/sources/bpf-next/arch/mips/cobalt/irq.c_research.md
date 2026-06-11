# Research: sources/bpf-next/arch/mips/cobalt/irq.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/irq.c`
- Purpose: Cobalt interrupt dispatch and controller initialization, combining GT641xx and legacy i8259 with MIPS CPU interrupt lines.
- Important symbols: `plat_irq_dispatch`, `arch_init_irq`.
- Dependencies/config: GT641xx IRQ helpers, i8259, MIPS CPU IRQ init, cascade IRQ registration.
- Integration role: routes IP2 to the GT641xx controller, IP6 to cascaded i8259, and IP3/IP4/IP5/IP7 directly to CPU IRQs.
- Risks: simple priority chain handles one pending source per entry; failed cascade IRQ requests are logged but not fatal.
- Study notes: unlike Octeon, this is a very small legacy controller stack with no IRQ domains.
