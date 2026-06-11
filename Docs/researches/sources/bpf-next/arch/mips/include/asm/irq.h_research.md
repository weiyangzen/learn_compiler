# Research: sources/bpf-next/arch/mips/include/asm/irq.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/irq.h`
- Purpose: main MIPS IRQ-stack and dispatch interface.
- Important symbols/config: IRQ stack sizing and `irq_stack[]`, `on_irq_stack()`, `irq_canonicalize()` for i8259 cascade remap, `plat_irq_dispatch`, `do_IRQ`, domain IRQ support, CP0 timer/perfcnt IRQ globals, and backtrace trigger hook.
- Dependencies/integration/risk: depends on SMP, MIPS MT regs, and generic IRQ core. Risk is architecture-specific assumptions about IRQ stack frame layout and CP0 interrupt numbering on pre-R2 vs R2+.
