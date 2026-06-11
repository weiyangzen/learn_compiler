# Research: sources/bpf-next/arch/mips/mti-malta/malta-int.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-int.c`
- Purpose: Malta interrupt-controller glue, especially South Bridge i8259 polling and CoreHi fatal handling.
- Important symbols/config: `mips_pcibios_iack()` performs a PCI IACK cycle differently per system controller; `corehi_irqdispatch()` dumps controller-specific diagnostic registers then `die()`s; `arch_init_irq()` reserves i8259 virqs, initializes irqchips, optionally MSC interrupt routing, and requests the CoreHi IRQ.
- Dependencies/integration: interfaces between generic MIPS IRQ code, i8259, MSC/GIC/VEIC modes, and Malta controller registers.
- Risks/study notes: controller dispatch paths are hardware-specific and fatal on unexpected CoreHi interrupts. Reserving i8259 descriptors early is a subtle but important ordering fix.
