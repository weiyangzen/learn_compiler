# Research: sources/bpf-next/arch/sh/boards/of-generic.c

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/boards/of-generic.c`
Purpose: generic SH machine vector for DT-booted systems, including IRQ init, reserved-memory scan, model naming, and SMP method selection. Key symbols: `dummy_smp_ops`, `sh_of_smp_probe()`, `sh_of_mem_reserve()`, `sh_of_setup()`, `sh_of_init_irq()`, `sh_of_clk_init()`, `sh_of_generic_mv`. Dependencies/integration: uses OF CPU iteration, irqchip init, optional `of_clk_init()`, SH machine-vector globals, and weak arch hooks. Risks/study notes: falls back to dummy SMP ops if no `enable-method` matches `__cpu_method_of_table`; `mv_irq_demux` is explicitly a temporary pass-through.
