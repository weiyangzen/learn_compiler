# Research: sources/bpf-next/drivers/media/pci/b2c2/Makefile

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/pci/b2c2/Makefile`
Build rules for the FlexCop PCI driver, conditionally adding `flexcop-dma.o` and always including `flexcop-pci.o`, plus an include path into shared B2C2 common code. Integration role is composing the PCI-specific front with shared helper headers. Study note: DMA support is compiled only when the PCI driver itself is enabled, reflecting split transport/core responsibilities.
