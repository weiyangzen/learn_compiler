# Research: sources/bpf-next/drivers/comedi/drivers/amplc_dio200_common.c

Source group: `group-001201-831725a0fe62`
Grouped report: `Docs/researches/groups/group-001201-831725a0fe62_research.md`

## `sources/bpf-next/drivers/comedi/drivers/amplc_dio200_common.c`
- Core implementation shared by DIO200 ISA/PCI(e) drivers. Important pieces are the I/O-vs-MMIO helpers with PCIe offset shifting, interrupt pseudo-subdevice logic (`dio200_subdev_intr_*`), clock/gate source routing for 8254 counters, 8255 DIO direction/state handling, and the PCIe-only 32-bit timestamp timer subdevice (`DIO200_TS_*`).
- Integration role is high: it allocates and initializes all Comedi subdevices based on `dio200_board` descriptors, and requests the shared IRQ if an interrupt subdevice exists. Risks: only one `read_subdev`/interrupt stream is supported per device, interrupt handling depends on temporarily disabling enabled sources to clear latched status, and PCIe “enhanced” register spacing means offset math is easy to misuse when extending the driver.
