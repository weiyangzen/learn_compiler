# Research: sources/bpf-next/drivers/irqchip/irq-ingenic-tcu.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-ingenic-tcu.c`
- Purpose: IRQ controller front-end for the Ingenic timer/counter unit, cascading timer flag registers into Linux IRQs.
- Important symbols: `ingenic_tcu_intc_cascade()`, custom generic-chip callbacks that ACK via `TFCR`, enable via `TMCR`, disable via `TMSR`, and one linear domain covering 32 timer bits.
- Dependencies/integration: regmap from the TCU syscon/MFD layer, generic irqchip support, and multiple parent IRQ lines that all use the same chained handler.
- Risks/study notes: the same handler is intentionally attached to every parent line and discovers the active timer bits by reading TFR/TMR, so the parent line itself is mostly a wakeup source. `struct ingenic_tcu` contains a `clk` field unused in this file.
