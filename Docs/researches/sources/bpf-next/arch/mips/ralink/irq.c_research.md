# Research: sources/bpf-next/arch/mips/ralink/irq.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/irq.c`
Purpose: legacy Ralink interrupt controller driver and top-level interrupt dispatch. Key symbols: INTC register map, `ralink_intc_irq_chip`, `plat_irq_dispatch()`, chained `ralink_intc_irq_handler()`, legacy irqdomain creation in `intc_of_init()`, and exported perfcount IRQ getter. Dependencies: DT mapping, raw MMIO, MIPS CP0 cause/status handling, and generic irqdomain APIs. Integration role: installs SoC INTC as a cascaded controller under CPU IRQ2, routes raw sources to fixed MIPS IRQ lines, and provides compare/perfcount interrupt identities. Risks/study notes: dispatch ordering is hard-coded by IP bits; only the first set INTC status bit is handled per chained invocation via `__ffs(pending)`.
