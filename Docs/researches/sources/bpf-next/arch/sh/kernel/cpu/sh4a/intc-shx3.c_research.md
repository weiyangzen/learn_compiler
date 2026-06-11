# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/intc-shx3.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/intc-shx3.c`
Tiny SH-X3 interrupt-controller glue focused on user interrupt masking and optional balancing. `irq_lookup()`/`irq_finish()` are compiled only with `CONFIG_INTC_BALANCING` and use `INTACK`/`INTACKCLR` to acknowledge routed interrupts, while `shx3_irq_setup()` registers `INTC_USERIMASK` at `arch_initcall` time. Dependencies are raw MMIO access and the SH INTC core (`register_intc_userimask`, `irq2evt`). Risk is that the file assumes exact MMIO semantics and returns `NO_IRQ_IGNORE` when `INTACK` bit 0 is clear, so any silicon deviation affects delivery.
