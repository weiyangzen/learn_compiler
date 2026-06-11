# Research: sources/bpf-next/drivers/fpga/xilinx-spi.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fpga/xilinx-spi.c`
- Purpose: SPI transport driver for Xilinx slave-serial programming, again layered on `xilinx-core`.
- Important symbols: `xilinx_spi_write()` chunks writes into `SZ_4K` `spi_write()` calls; probe allocates a `xilinx_fpga_core`, sets `core->dev` and `core->write`, then calls `xilinx_core_probe()`.
- Dependencies/integration: SPI device/OF matching, SPI core, and shared Xilinx core logic.
- Risks: fixed 4 KiB chunking is pragmatic but not negotiated with controller limits. Errors during transfer are logged and returned directly; there is no retry or transport-specific recovery.
- Study notes: because `xilinx-core` may call `write()` with padding bytes during completion, the SPI path must behave identically for normal payload and completion clocks.
