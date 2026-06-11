# Research: sources/bpf-next/arch/mips/pic32/common/irq.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pic32/common/irq.c`
Purpose: PIC32 arch interrupt initialization shim. Key symbol: `arch_init_irq()` simply calls `irqchip_init()`. Dependencies: generic IRQ chip framework and board DT-provided irqchips. Integration role: delegates all real interrupt topology to irqchip drivers. Study note: no PIC32-specific masking/dispatch logic is in this file.
