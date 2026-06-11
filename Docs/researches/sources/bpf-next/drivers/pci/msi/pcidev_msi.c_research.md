# Research: sources/bpf-next/drivers/pci/msi/pcidev_msi.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/pcidev_msi.c`
- Purpose: unconditional early capability sanitization for every PCI device. `pci_msi_init()` and `pci_msix_init()` locate capabilities and forcibly clear enabled bits left by firmware/boot state.
- Important symbols/config: non-64-bit MSI devices get `dev->msi_addr_mask = DMA_BIT_MASK(32)`.
- Dependencies/integration/risk: runs independently of `CONFIG_PCI_MSI` core enablement so later code sees clean starting state. Risk is minimal; it intentionally normalizes hardware before drivers opt in.
