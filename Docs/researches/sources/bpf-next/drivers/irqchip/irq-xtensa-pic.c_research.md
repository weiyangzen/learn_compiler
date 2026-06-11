# Research: sources/bpf-next/drivers/irqchip/irq-xtensa-pic.c

Source group: `group-002062-0a054dea06f2`
Grouped report: `Docs/researches/groups/group-002062-0a054dea06f2_research.md`

## `sources/bpf-next/drivers/irqchip/irq-xtensa-pic.c`
Purpose: basic Xtensa built-in PIC driver without the MX distributor layer. Important symbols are the simple xlate op, direct mask/unmask/ack/retrigger methods manipulating `intenable/intclear/intset`, and legacy vs linear root-domain creation. Dependencies are Xtensa architecture interrupt CSR helpers and optional OF early init. Integration role: it establishes the default IRQ domain for built-in interrupt lines and relies on shared `xtensa_irq_map()` from the Xtensa irqchip support code. Risks/study notes: very small driver surface; retrigger is limited to software interrupts, and all routing/affinity features from the MX variant are absent.
