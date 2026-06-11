# Research: sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_spi.c

Source group: `group-002305-c381ad6b654a`
Grouped report: `Docs/researches/groups/group-002305-c381ad6b654a_research.md`

## `sources/bpf-next/drivers/misc/lis3lv02d/lis3lv02d_spi.c`
- Purpose: SPI transport layer for the LIS3LV02D core.
- Important symbols:
  - Bus ops: `lis3_spi_read()`, `lis3_spi_write()`, `lis3_spi_init()`.
  - Probe/remove and simple system PM: `lis302dl_spi_probe()`, `lis302dl_spi_remove()`, suspend/resume helpers.
- Dependencies/integration:
  - Also reuses the global `lis3_dev` core object and invokes `lis3lv02d_init_device()`.
  - Optional OF parsing for `"st,lis302dl-spi"`.
- Risks:
  - Same singleton limitation as the I2C frontend.
  - SPI init always sets `CTRL1_PD0|Xen|Yen|Zen`, which is correct for classic variants but less parameterized than the I2C path.
  - No runtime PM integration here; only system sleep callbacks.
- Study notes:
  - The transport code is intentionally minimal; nearly all functionality lives in the shared core.
