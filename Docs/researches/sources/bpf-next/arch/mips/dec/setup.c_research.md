# Research: sources/bpf-next/arch/mips/dec/setup.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/setup.c`
Purpose: central DEC machine setup for bus errors, interrupt routing tables, board IRQ priorities, and IRQ registration. Key symbols: global `dec_kn_slot_base/size`, `dec_tc_bus`, `ioasic_base`, `dec_interrupt[]`, `cpu_mask_nr_tbl`, `asic_mask_nr_tbl`, `dec_be_init()`, `dec_init_kn*()`, `arch_init_irq()`. Dependencies/integration: ties together machine ID from PROM, board-specific IRQ maps, `mips_cpu_irq_init()`, `init_kn02_irqs()`, `init_ioasic_irqs()`, BE handlers, and late registration of FPU/cascade/bus/HALT IRQs. Risks/study: routing tables are large static truth tables and easy to drift; several machines still `panic("Don't know how to set this up!")`; FPU/HALT IRQs are conditionally removed based on CPU capabilities.
