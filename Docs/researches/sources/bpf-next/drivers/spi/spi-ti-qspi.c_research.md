# Research: sources/bpf-next/drivers/spi/spi-ti-qspi.c

Source group: `group-003311-a6c1c1525a31`
Grouped report: `Docs/researches/groups/group-003311-a6c1c1525a31_research.md`

## `sources/bpf-next/drivers/spi/spi-ti-qspi.c`
- Purpose: TI QSPI master driver with classic SPI transfers plus optimized `spi-mem` read support through memory mapping and optional DMA memcpy from the mapped window.
- Important symbols: `struct ti_qspi` stores controller context cache, mapped window state, syscon-backed chipselect switch, DMA bounce buffer/channel, and current command/device-control words. `ti_qspi_exec_mem_op()` is the key `spi-mem` fast path; `ti_qspi_start_transfer_one()` handles regular SPI messages.
- Configuration details: regular transfers are half-duplex and manually emit command/data register writes using `qspi_write_msg()` / `qspi_read_msg()`. `spi-mem` fast path only supports reads with address bytes present and within the MMIO window; out-of-window reads fall back by returning `-EOPNOTSUPP`. Per-op frequency is advertised through `mem_caps.per_op_freq`.
- Dependencies/integration: integrates both `spi_controller` and `spi_controller_mem_ops`; uses runtime PM autosuspend, clock framework, optional syscon phandle `syscon-chipselects`, optional memory-mapped resource `qspi_mmap`, and DMA memcpy capability rather than slave DMA.
- Risks: fast path is read-only; writes and unsupported op shapes fall back outside this file. The regular message path serializes all work under `list_lock`, and memory-map enable/disable must track `current_cs` correctly to avoid stale chip-select routing.
- Study notes: good example of a hybrid SPI/QSPI flash controller that bridges traditional SPI transfers with `spi-mem`-style direct reads and DMA-assisted bounce buffering.
