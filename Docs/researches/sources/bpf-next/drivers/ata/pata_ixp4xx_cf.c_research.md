# Research: sources/bpf-next/drivers/ata/pata_ixp4xx_cf.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_ixp4xx_cf.c`
Platform/libata driver for CompactFlash on Intel IXP4xx expansion bus in TrueIDE mode. It dynamically reprograms chipselect timing and bus width between 8-bit register accesses and 16-bit data transfers.

- Important symbols: `struct ixp4xx_pata` stores the host, syscon `regmap`, chipselect timing register index, and separate cmd/ctl mappings; timing constants encode expansion-bus waveforms for PIO0-4 in 8-bit and 16-bit modes.
- Data path: `ixp4xx_set_piomode()` always configures 8-bit timing for register access; `ixp4xx_mmio_data_xfer()` takes the port lock, flips to 16-bit mode for payload transfers, handles odd trailing bytes manually, then restores 8-bit mode.
- Probe/init: `ixp4xx_pata_probe()` derives chipselect index from DT `reg`, gets parent syscon regmap, maps cmd and ctl resources separately, forces IRQ rising-edge type, and customizes libata port wiring with endian-dependent address swizzling in `ixp4xx_setup_port()`.
- Integration role: DT-driven single-port PIO-only storage driver with `compatible = "intel,ixp4xx-compact-flash"`.
- Risks/study notes: ATAPI is disabled via `ATA_FLAG_NO_ATAPI`; the driver assumes expansion-bus retiming is cheap and safe on each transfer; little-endian address swizzling is subtle and easy to misread.
