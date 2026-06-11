# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci.h

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci.h`
- Purpose: shared PCI SDHCI definitions: device IDs, match macros, per-chip fixup interface, and runtime container structs for PCI SDHCI hosts.
- Important symbols/configuration: `SDHCI_PCI_DEVICE`, `SDHCI_PCI_SUBDEVICE`, and `SDHCI_PCI_DEVICE_CLASS` build PCI ID table entries tied to `sdhci_<cfg>` fixup structs; `struct sdhci_pci_fixes` is the main extension surface for vendor drivers; `struct sdhci_pci_slot` and `struct sdhci_pci_chip` hold host/chip state; `sdhci_pci_priv()` exposes per-slot private storage.
- Dependencies/integration: consumed by all PCI-specific glue files; forward-declares `sdhci_pci_uhs2_add_host`, `sdhci_pci_resume_host`, `sdhci_pci_enable_dma`, and extern fixup tables.
- Risks/study notes: the `driver_data = &(sdhci_##cfg)` convention means symbol naming must match precisely; many behaviors are optional function pointers, so understanding a concrete controller requires following which callbacks its `fixes` table populates.
