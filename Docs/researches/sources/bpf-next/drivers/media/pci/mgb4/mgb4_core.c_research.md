# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.c`
- **Purpose/integration:** Main PCI probe/remove path for MGB4. It enables PCIe/MSI-X/64-bit DMA, instantiates an AMD XDMA platform device, maps MGB4 register regions, creates Xilinx SPI/I2C platform devices, exposes PCI sysfs/HWMON/debugfs, reads flash-backed serial/module information, and conditionally creates V4L2 input/output plus IIO trigger devices.
- **Risks/study notes:** This driver heavily reuses child platform devices and external subsystems, so lifetime/unwind correctness is the main complexity. Module-type detection is enforced against FPGA firmware type (`0xC4 >> 24`), which is an important runtime compatibility gate. `flashid` is global and used to synthesize unique MTD partition names.
