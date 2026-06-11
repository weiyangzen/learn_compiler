# Research: sources/bpf-next/drivers/pci/pci-stub.c

Source group: `group-002959-2c8b6a13e351`
Grouped report: `Docs/researches/groups/group-002959-2c8b6a13e351_research.md`

## `sources/bpf-next/drivers/pci/pci-stub.c`
- Purpose: generic reservation driver that binds devices away from their functional drivers, typically for assignment/isolation workflows.
- Important symbols: module parameter `ids` with colon/comma parsing; `stub_driver` with no static `id_table`, trivial `pci_stub_probe()`, and `driver_managed_dma = true`; module init adds dynamic IDs through `pci_add_dynid()`.
- Dependencies/config: relies on PCI dynamic-ID support exposed by the core driver layer; regular module init/exit lifecycle.
- Integration role: administrative tool driver that makes a device claimable by `pci-stub` through boot/module parameters or sysfs `new_id`, without providing actual device services.
- Risks/study notes: invalid `ids` entries only warn and are skipped; because it sets `driver_managed_dma`, generic DMA/IOMMU default-domain setup is bypassed; once bound, the device is effectively withheld from normal drivers.
