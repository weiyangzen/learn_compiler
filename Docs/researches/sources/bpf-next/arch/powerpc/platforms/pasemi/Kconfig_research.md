# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/Kconfig

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/Kconfig`
Purpose: platform and feature selection for PA Semi PWRficient systems.

Important symbols/configuration: `CONFIG_PPC_PASEMI` selects MPIC, forced PCI, hash MMU, broken MPIC regread handling; submenu enables Nemo motherboard support, IOMMU, forced-DMA-through-IOMMU, and GPIO-backed MDIO.

Dependencies: Kconfig only.

Integration role: explains optional code paths in `pci.c`, `iommu.c`, `gpio_mdio.c`, and Nemo-specific branches in `setup.c`.

Risks: IOMMU force option changes DMA behavior materially; Nemo option implies southbridge/i8259 workarounds.

Study notes: use this section to map which runtime branches are compile-time gated.
