# Research: sources/bpf-next/drivers/input/rmi4/rmi_spi.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_spi.c`
- Purpose: SPI transport driver for RMI devices, with support for optional per-byte read/write delays from platform data/DT.
- Important symbols: `struct rmi_spi_xport`, transfer pool manager `rmi_spi_manage_pools()`, generic `rmi_spi_xfer()`, page select via `rmi_set_page()`, and DT parsing for `spi-rx-delay-us` / `spi-tx-delay-us`.
- Dependencies: SPI core, `rmi_driver.h` transport registration, OF property helpers, optional platform SPI configuration (`bits_per_word`, `mode`, delays).
- Integration role: transport backend converting generic RMI block I/O into SPI messages, including buffer pooling for DMA-safe and delayed transfers.
- Risks: `rmi_set_page()` updates `rmi_spi->page` when `ret` is nonzero rather than on success, which appears inverted and can corrupt page tracking after failures; `RMI_SPI_V2_*` op cases are declared but not implemented in command packing here.
- Study notes: the transport is mostly buffer/message construction. The per-byte delay mode explains why it maintains arrays of `spi_transfer` objects.
