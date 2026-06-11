# Research: sources/bpf-next/arch/mips/kernel/irq-msc01.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/irq-msc01.c`
Purpose: IRQ controller support for the MSC01/SOC-it interrupt controller, including VEIC/EIC-aware behavior.

Key symbols/configuration: `mask_msc_irq()`, `unmask_msc_irq()`, level/edge `irq_chip` instances, `ll_msc_irq()`, `msc_bind_eic_interrupt()`, and `init_msc_irqs()`. Global state includes mapped base `_icctrl_msc` and `irq_base`.

Dependencies/integration: direct MMIO through `MSCIC_READ/WRITE`, CPU feature `cpu_has_veic`, platform hook `board_bind_eic_interrupt`, and generic handlers `handle_edge_irq` / `handle_level_irq`.

Risks/study notes: edge IRQ ack on VEIC toggles `MSC01_IC_SUP` edge state manually; non-VEIC uses `EOI`. Initialization mixes controller programming with irqdomain-style Linux IRQ registration, so wrong `irqbase`/map tables would misroute interrupts.
