# Research: sources/bpf-next/arch/m68k/virt/ints.c

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/m68k/virt/ints.c`
Purpose: interrupt controller backend for the QEMU/goldfish virtual machine. Important symbols are `virt_init_IRQ`, `goldfish_pic_irq`, `virt_irq_enable/disable/startup`, and `virt_nmi_handler`; dependencies include bootinfo-provided MMIO bases, chained IRQ handlers, and resource reservation of PIC windows. Study note: IRQ numbering is remapped from `IRQ_USER` in 32-source PIC blocks, so understanding `GF_PIC/GF_IRQ` is key.
