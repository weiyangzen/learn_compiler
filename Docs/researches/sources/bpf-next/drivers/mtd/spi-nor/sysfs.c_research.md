# Research: sources/bpf-next/drivers/mtd/spi-nor/sysfs.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/sysfs.c`
- Purpose: exports small SPI-NOR identification metadata and raw SFDP contents through sysfs.
- Important symbols: read-only text attributes `manufacturer`, `partname`, `jedec_id`; binary attribute `sfdp`; visibility callbacks `spi_nor_sysfs_is_visible()` and `spi_nor_sysfs_is_bin_visible()` suppress files when backing data is absent.
- Dependencies: walks from `struct device` -> `spi_device` -> `spi_mem` -> `spi_nor`; uses standard sysfs helpers like `sysfs_emit()` and `memory_read_from_buffer()`.
- Integration role: `spi_nor_sysfs_groups[]` is the exported attribute-group array consumed by the SPI-NOR device registration path elsewhere in the subsystem.
- Risks: `sfdp_read()` assumes `nor->sfdp` exists because visibility gating hid the file; this is normal sysfs usage but worth remembering if the group is ever reused differently.
- Study notes: this file is intentionally thin; it is a good map of which runtime identification fields the subsystem considers stable enough to publish.
