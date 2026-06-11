# Research: sources/bpf-next/arch/mips/pci/fixup-bcm63xx.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/fixup-bcm63xx.c`
- Purpose: BCM63xx PCI IRQ mapping hooks.
- Key symbols/config: `pcibios_map_irq()` always returns `bcm63xx_get_irq_number(IRQ_PCI)`; `pcibios_plat_dev_init()` is a no-op.
- Dependencies/integration: ties generic PCI discovery to BCM63xx CPU interrupt numbering from `<bcm63xx_cpu.h>`.
- Risks/study notes: single shared IRQ model; no slot/pin differentiation.
