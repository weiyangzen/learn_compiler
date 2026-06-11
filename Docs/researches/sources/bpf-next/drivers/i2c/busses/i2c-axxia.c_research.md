# Research: sources/bpf-next/drivers/i2c/busses/i2c-axxia.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-axxia.c`
- Purpose: LSI Axxia API2C controller driver supporting master transfers, a special 2-message sequence mode, bus recovery by GPIO-style SCL toggling, and optional slave mode.
- Important symbols/config: `axxia_i2c_init()`, `axxia_i2c_xfer_seq()`, `axxia_i2c_xfer_msg()`, ISR `axxia_i2c_isr()`, FIFO helpers, wait-timer programming, quirks `.max_read_len/.max_write_len = 255`, `SEQ_LEN=2`, `FIFO_SIZE=8`.
- Dependencies/integration: uses a real input clock (`i2c_clk`), DT `clock-frequency`, `i2c_generic_scl_recovery`, `i2c_slave_event()`, and standard I2C core address helpers for 7/10-bit addressing.
- Risks/study notes: controller limit of 255 bytes is enforced through adapter quirks and comments; timeout/error recovery often reinitializes the block and may call `i2c_recover_bus()`; sequence mode is a hardware-specific fast path only for write-then-read to the same address.
