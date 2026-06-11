# Research: sources/bpf-next/arch/mips/pci/fixup-malta.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-malta.c`
- Purpose: Malta board IRQ routing and Intel PIIX4 host/southbridge quirks.
- Key symbols/config: `irq_tab` provides slot/pin swizzling; `pci_irq[]` is populated at runtime from PIIX4 PIRQ routing registers. Fixups configure PM I/O base, SERIRQ, IDE decode, delayed transaction support, ISA DMA top-of-memory, and special cycle handling.
- Dependencies/integration: uses PIIX4 register definitions from `<asm/mips-boards/piix4.h>` and standard PCI fixup hooks.
- Risks/study notes: routing is two-stage: logical PCI pin -> `PCIA..PCID` -> PIIX4-programmed ISA IRQ. If `pci_irq[]` is wrong or uninitialized, every downstream mapping is wrong.
