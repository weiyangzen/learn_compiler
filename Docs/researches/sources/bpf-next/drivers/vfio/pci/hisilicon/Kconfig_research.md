# Research: sources/bpf-next/drivers/vfio/pci/hisilicon/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/hisilicon/Kconfig`
- Purpose: config gate for the HiSilicon ACC VFIO PCI variant driver.
- Important symbols/config: `HISI_ACC_VFIO_PCI`, depends on ARM64 or 64-bit COMPILE_TEST, PCI MSI, and several HiSilicon crypto accelerator drivers; selects `VFIO_PCI_CORE`.
- Dependencies/integration: only available when the underlying HiSilicon QM accelerator ecosystem is present.
- Risks: migration support in code depends further on hardware version and PF driver availability, beyond this Kconfig.
- Study notes: the dependency list hints this is not a generic PCI wrapper but a specialized integration with active accelerator drivers.
