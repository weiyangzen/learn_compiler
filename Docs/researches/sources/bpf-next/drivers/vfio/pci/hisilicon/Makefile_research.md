# Research: sources/bpf-next/drivers/vfio/pci/hisilicon/Makefile

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/hisilicon/Makefile`
- Purpose: builds the HiSilicon ACC VFIO PCI variant driver.
- Important symbols/config: single object `hisi_acc_vfio_pci.o`.
- Dependencies/integration: compile gate is `CONFIG_HISI_ACC_VFIO_PCI`.
- Risks: none in-file.
- Study notes: all logic is concentrated in one large source plus its header.
