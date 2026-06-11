# Research: sources/bpf-next/drivers/spi/spi-stm32-qspi.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-stm32-qspi.c`
- Purpose: earlier STM32 QSPI spi-mem driver for dual/quad/octal-like flash access, with indirect, memory-mapped, DMA, and automatic status polling support.
- Important symbols: `struct stm32_qspi` keeps flash-bank metadata, MM region, DMA channels, mode state, and lock; `stm32_qspi_send()` programs prescaler/flash select, DLR/CCR/AR, then performs DMA or polled data transfer and abort handling; `stm32_qspi_setup()` records per-flash prescaler and optionally enables dual-flash mode via `CR_DFM`.
- Dependencies/config: uses runtime PM, reset, DMA `"rx"`/`"tx"`, separate `"qspi"` and `"qspi_mm"` memory resources, GPIO descriptors for CS, and OF compatible `st,stm32f469-qspi`.
- Integration role: provides `spi_controller_mem_ops` plus a generic message path that merges dummy-byte transfers, similar to the newer OSPI driver but with older register layout.
- Risks/study notes: `stm32_qspi_get_mode()` collapses any `buswidth >= 4` to quad mode, so true octal signaling is not represented in CCR; abort/error handling is centralized and robust, but direct-message support has the same opcode/address limitations as the OSPI variant.
