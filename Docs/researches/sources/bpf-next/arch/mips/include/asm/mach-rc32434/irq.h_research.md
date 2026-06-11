# Research: sources/bpf-next/arch/mips/include/asm/mach-rc32434/irq.h

Source group: `group-000775-5f25c565feac`
Grouped report: `Docs/researches/groups/group-000775-5f25c565feac_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-rc32434/irq.h`
Purpose: RC32434 interrupt-numbering and group-layout header. Important symbols are `NR_IRQS`, interrupt-controller base formulas, group bases, and named IRQs for UART/Ethernet/GPIO mapping; it depends on `asm/mach-generic/irq.h` and `rb.h` for `REGBASE`. Integration is the bridge between hardware interrupt groups and Linux virq numbering; study note: the comments around group numbering are terse, so tracing actual group-to-source wiring is necessary before changing mappings.
