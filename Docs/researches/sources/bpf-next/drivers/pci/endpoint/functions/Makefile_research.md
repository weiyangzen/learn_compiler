# Research: sources/bpf-next/drivers/pci/endpoint/functions/Makefile

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/Makefile`
- Purpose: build rules for endpoint function drivers.
- Important configuration: `pci-epf-mhi.o` is built under `CONFIG_PCI_EPF_MHI`; other objects correspond directly to the Kconfig entries.
- Integration role: confirms `pci-epf-mhi.c` is a standalone EPF driver plugged into the generic endpoint framework.
- Study notes: no extra logic here beyond config-to-object mapping.
