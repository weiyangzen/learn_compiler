# Research: sources/bpf-next/drivers/irqchip/irq-lpc32xx.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-lpc32xx.c`
- Purpose: NXP LPC32xx MIC/SIC interrupt controller support, with one top-level MIC and optional cascaded SIC blocks.
- Important symbols: `struct lpc32xx_irq_chip`, register helpers `lpc32xx_ic_read/write`, IRQ ops `mask/unmask/ack/set_type`, top-level `lpc32xx_handle_irq()`, cascade `lpc32xx_sic_handler()`, `lpc32xx_of_ic_init()`.
- Dependencies/integration: OF-only, linear irq domain, MIC installs `set_handle_irq()`, SIC instances parse multiple parent IRQs and attach chained handlers.
- Risks: global `lpc32xx_mic_irqc` assumes one MIC; SIC chaining loops through all parent IRQs without explicit error handling; type handling logs unsupported types but otherwise expects classic level/edge semantics.
- Study notes: a straightforward split design: MIC is root exception handler, SICs are second-level demuxers.
