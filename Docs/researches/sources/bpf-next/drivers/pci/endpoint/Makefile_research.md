# Research: sources/bpf-next/drivers/pci/endpoint/Makefile

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/endpoint/Makefile`
- Purpose: build rules for the endpoint core and optional features.
- Important configuration: `PCI_ENDPOINT` builds `pci-epc-core.o`, `pci-epf-core.o`, `pci-epc-mem.o`, and the `functions/` subtree; configfs and MSI doorbell support add `pci-ep-cfs.o` and `pci-ep-msi.o`.
- Integration role: shows that endpoint functions are layered on top of shared endpoint controller/function core objects.
- Study notes: useful for understanding which code exists unconditionally once endpoint support is enabled.
