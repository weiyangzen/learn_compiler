# Research: sources/bpf-next/drivers/i2c/busses/i2c-stm32.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-stm32.c`
- Purpose: Shared STM32 I2C DMA helper implementation used by STM32-family bus drivers.
- Important symbols/config: `stm32_i2c_dma_request()` allocates `struct stm32_i2c_dma`, requests `"tx"` and `"rx"` channels, and configures slave addresses/widths/bursts; `stm32_i2c_prep_dma_xfer()` maps the caller buffer, prepares a single DMA descriptor, installs completion callback, and issues the transfer; `stm32_i2c_dma_free()` releases channels and clears bookkeeping.
- Dependencies/integration: Depends on DMAEngine, DMA mapping API, and per-controller physical register offsets (`phy_addr + txdr_offset/rxdr_offset`). It is consumed by STM32F7-class drivers for DMA-backed transfers.
- Risks/study notes: This file does not unmap on completion; callers must unmap in their DMA callback/error paths. Only single-buffer slave transfers are supported, and failures after mapping but before submission must flow through the caller’s recovery discipline.
