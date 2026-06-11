# Research: sources/bpf-next/arch/mips/pci/pci-bcm47xx.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-bcm47xx.c`
- Purpose: BCM47xx PCI platform-device initialization bridge for SSB/BCMA-based buses.
- Key symbols/config: `pcibios_map_irq()` returns `0`, while real setup happens in `pcibios_plat_dev_init()` by delegating to either `ssb_*` or `bcma_*` helpers and then storing `dev->irq`.
- Dependencies/integration: conditional on `CONFIG_BCM47XX_SSB` / `CONFIG_BCM47XX_BCMA`, and keyed by runtime `bcm47xx_bus_type`.
- Risks/study notes: IRQ mapping is intentionally deferred to bus-framework-specific helpers; the generic `pcibios_map_irq()` return value is not informative on its own.
