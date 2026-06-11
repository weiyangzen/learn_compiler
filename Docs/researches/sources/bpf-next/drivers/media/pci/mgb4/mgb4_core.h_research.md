# Research: sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mgb4/mgb4_core.h`
- **Purpose/integration:** Core MGB4 state model. Defines hardware frequency, device counts, module-type macros (`MGB4_IS_*`, `MGB4_HAS_VOUT`), DMA channel bookkeeping, and the main `mgb4_dev` object that owns PCI, XDMA, mapped regs, child platform devices, MTD naming, I2C lock, debugfs, and instantiated video/IIO devices.
- **Risks/study notes:** Module-type macros decode `module_version >> 4`, so the low nibble is a revision and the high nibble is a family/type. `io_reconfig` is the global serialization bit used by sysfs and queue setup.
