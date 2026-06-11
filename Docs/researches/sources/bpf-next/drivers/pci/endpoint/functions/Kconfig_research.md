# Research: sources/bpf-next/drivers/pci/endpoint/functions/Kconfig

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/Kconfig`
- Purpose: Kconfig menu for individual PCI endpoint function drivers.
- Important configuration: includes test (`PCI_EPF_TEST`), NTB (`PCI_EPF_NTB`, `PCI_EPF_VNTB`), and MHI (`PCI_EPF_MHI`) endpoint functions.
- Dependencies/integration: all depend on `PCI_ENDPOINT`; specific features additionally depend on `NTB`, `MHI_BUS_EP`, or `CONFIGFS_FS`.
- Study notes: `PCI_EPF_MHI` is the enable switch for the driver in this manifest.
