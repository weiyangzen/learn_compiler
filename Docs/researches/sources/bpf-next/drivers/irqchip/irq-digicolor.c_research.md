# Research: sources/bpf-next/drivers/irqchip/irq-digicolor.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-digicolor.c`
- Purpose: Conexant Digicolor 64-line interrupt controller using two 32-bit banks and generic-chip helpers.
- Important symbols: register pairs for enable, status, and clear in low and xlow banks; singleton `digicolor_irq_domain`.
- Core flow: root handler loops forever, checking low-bank status first, then high-bank status, dispatching the first set bit found each iteration. Generic-chip instances handle ack/mask/unmask per bank.
- Integration: init maps controller MMIO, disables all interrupts, configures an external syscon (`UC_IRQ_CONTROL`) to select channel 1 regular IRQ mode, creates a linear generic-chip domain, then installs the root handler.
- Dependencies: relies on `syscon` phandle and `regmap` in addition to OF MMIO mapping.
- Risks/study notes: no explicit cleanup on failures after MMIO mapping; handler prefers low bank and handles one IRQ per iteration; syscon programming is mandatory for correct upstream routing.
