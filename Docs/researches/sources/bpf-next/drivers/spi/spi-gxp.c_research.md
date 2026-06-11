# Research: sources/bpf-next/drivers/spi/spi-gxp.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-gxp.c`
- Purpose: HPE GXP SPI flash interface driver exposing only `spi-mem` operations, not generic SPI message transfers.
- Important symbols/config: `struct gxp_spi` owns three MMIO regions (`reg_base`, `dat_base`, `dir_base`); `gxp_spi_read_reg()`/`write_reg()` issue register-style opcode transactions; `gxp_spi_read()` uses direct-mapped flash reads; `gxp_spi_write()` performs bounded buffered writes (`SPILDAT_LEN` cap). `gxp_spi_set_mode()` switches controller mode.
- Dependencies/integration: uses `spi_mem` controller ops (`exec_op` only), device-tree match data (`gxp_spi_data`), and per-chipselect state in `gxp_spi_chip`.
- Risks: `gxp_spi_write()` truncates each op to `SPILDAT_LEN` bytes and assumes upper layers split larger writes; direct reads offset CS0 by `0x4000000`; mode bits are effectively zero for current match data, so the implementation is narrowly tailored to flash memory use.
- Study notes: useful example of a minimal `spi-mem` host where address-bearing reads bypass command engines via a direct window.
