# Research: sources/bpf-next/arch/mips/ralink/irq-gic.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/ralink/irq-gic.c`
Purpose: minimal interrupt init shim for GIC-based Ralink platforms, mainly MT7621. Key symbols: exported `get_c0_perfcount_int()` and `arch_init_irq()`. Dependencies: generic irqchip init and MIPS GIC helpers. Integration role: defers full interrupt setup to generic GIC/DT code.
