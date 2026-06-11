# Research: sources/bpf-next/drivers/fpga/ts73xx-fpga.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/ts73xx-fpga.c`
- Purpose: platform FPGA manager driver for TS-73xx boards, programming an onboard Altera Cyclone II through simple MMIO registers.
- Important symbols: config/data register offsets, handshake bits (`TS73XX_FPGA_WRITE_DONE`, `TS73XX_FPGA_LOAD_OK`, `TS73XX_FPGA_CONFIG_LOAD`), and reset timing constants. Ops are `ts73xx_fpga_write_init`, `ts73xx_fpga_write`, `ts73xx_fpga_write_complete`.
- Dependencies/integration: uses `readb/writeb`, `readb_poll_timeout`, `udelay/usleep_range`, and registers with `devm_fpga_mgr_register()` from a `platform_driver`.
- Risks: byte-at-a-time programming is simple but potentially slow; there is no parsing or bitstream validation. `write_complete()` treats missing `LOAD_OK` as `-ETIMEDOUT`, which collapses several hardware-failure modes into one error.
- Study notes: the driver is a straightforward example of FPGA manager callbacks mapping onto bare-metal register protocol: reset, paced byte streaming, then load pulse and completion check.
