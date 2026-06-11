# Research: sources/bpf-next/drivers/irqchip/irq-ftintc010.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ftintc010.c`
- Purpose: Faraday FTINTC010/Gemini/Moxa interrupt controller driver for a 32-line root controller with programmable edge/level and polarity.
- Important symbols: `struct ft010_irq_data` carrying MMIO base, domain, and chip; static singleton `firq`.
- Core flow: root handler loops on `FT010_IRQ_STATUS`, dispatching the first set bit each time. Mask/unmask toggle bits in `FT010_IRQ_MASK`; ack writes a single-bit clear.
- Trigger programming: `ft010_irq_set_type()` edits MODE and POLARITY registers and switches the installed Linux flow handler between `handle_level_irq`, `handle_edge_irq`, or `handle_bad_irq`.
- Integration: init disables IRQ and FIQ masks, creates a simple domain, enables CPU idle polling workaround, and installs the architecture root handler.
- Risks/study notes: domain creation return value is not checked before `set_handle_irq`; the driver uses a single static instance; IRQs start mapped with `handle_bad_irq`, so consumers must program type before use.
