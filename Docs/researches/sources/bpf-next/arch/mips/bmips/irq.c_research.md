# Research: sources/bpf-next/arch/mips/bmips/irq.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bmips/irq.c`
Purpose: generic BMIPS DT-based IRQ setup. Important symbols: `smp_intc_dt_match`, `get_c0_compare_int()`, `arch_init_irq()`, `IRQCHIP_DECLARE` for MIPS CPU interrupt controller. Dependencies: OF/irqchip framework, BMIPS SMP IRQ affinity flag `bmips_tp1_irqs`. Integration: used by DT-based BMIPS generic boots instead of legacy board-specific IRQ code. Study note: SMP IRQ affinity support is conditionally disabled if the DT interrupt controller is not one of the known compatible blocks.
