# Research: sources/bpf-next/drivers/comedi/drivers/adv_pci_dio.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adv_pci_dio.c`
- Data-driven family driver for many Advantech PCI DIO boards. Important symbols are `dio_boardtype` and its subdevice/IRQ descriptors, byte-vs-word DI/DO helpers, edge-triggered async support on IRQ pseudo-DI subdevices (`pci_dio_asy_cmd*`), and `pci_dio_override_cardtype()` which probes PCI-1753E expansion hardware by temporary PCI BAR access.
- Integration role is broad: it builds combinations of pure DI/DO banks, 8255 groups, BoardID DI, optional 8254 timer, and IRQ-trigger subdevices under one PCI driver. Risks/study notes: correctness is table-driven and board-specific, interrupt logic only exists for some models, and PCI-1753E detection relies on magic undocumented-style register behavior noted as derived from another driver.
