# Research: sources/bpf-next/drivers/spi/spi-stm32.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-stm32.c`
- Purpose: unified STM32 SPI controller driver covering F4/F7/H7/MP25 generations, host and optional device mode, IRQ/poll/DMA paths, and extensive per-compatible register abstractions.
- Important symbols: `struct stm32_spi_cfg` is the central per-compatible vtable; `struct stm32_spi` stores transfer state, DMA/MDMA resources, FIFO properties, and runtime configuration; `stm32_spi_transfer_one_setup()` computes communication mode, BPW, speed divisor, idleness, and word count; `stm32_spi_transfer_one_dma()` can chain RX DMA into MDMA using SRAM staging; `stm32_spi_prepare_msg()` applies CPOL/CPHA/LSB/CS-high/RDY.
- Dependencies/config: heavy use of SPI core (`optimize_message`, `prepare_message`, `unprepare_message`, target abort), DMAengine, optional SRAM `gen_pool`, runtime PM, optional reset, OF match data, and optional `spi-slave` DT property.
- Integration role: this is the main general-purpose STM32 SPI driver; compatible tables select register layout and behaviors for F4/F7/H7/MP25, including FIFO detection, BPW limits, TSIZE limits, and device-mode capability.
- Risks/study notes: code is abstraction-dense, so tracing a concrete SoC means following `cfg` function pointers first; DMA fallback-to-IRQ is intentional; MP25 “limited feature set” handling changes BPW and TSIZE semantics and is easy to miss.
