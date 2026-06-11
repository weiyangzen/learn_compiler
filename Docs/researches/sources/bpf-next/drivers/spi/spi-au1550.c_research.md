# Research: sources/bpf-next/drivers/spi/spi-au1550.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-au1550.c`
- Purpose: Au1550 PSC SPI host driver using `spi_bitbang`, with either DMA (for 4..8-bit words) or IRQ-driven PIO (for 9..24-bit words), plus platform callbacks for chip-select activation/deactivation.
- Important symbols: `struct au1550_spi` stores register block, transfer cursors, function pointers selected by word size, DMA channels, temporary RX DMA buffer, and completion. `au1550_spi_bits_handlers_set()` selects DMA vs PIO helpers; `au1550_spi_dma_txrxb()` and `au1550_spi_pio_txrxb()` are the main data paths; IRQs are routed through `irq_callback`.
- Configuration details: supported BPW range is 4..24; baud programming is via `au1550_spi_baudcfg()` using PSC main clock/divider math; a module parameter `usedma` globally enables DMA attempts; DMA uses preconfigured 8-bit channels only.
- Dependencies/integration: depends on Alchemy platform headers/types, platform data `struct au1550_spi_info`, explicit IORESOURCEs for IRQ/DMA/MMIO, Au1xxx DBDMA APIs, and the SPI bitbang core.
- Risks: DMA path relies on temporary RX buffering even for TX-only transfers to detect completion; DMA descriptor submission uses `virt_to_phys(hw->rx)`/`virt_to_phys(hw->tx)` after DMA mapping work, which is notable and hardware-specific; extensive reliance on platform data and legacy SoC APIs makes portability narrow.
- Study notes: this driver’s structure is very callback-heavy. The most important thing to track is when it switches between DMA and PIO based on BPW and whether PSC events signal normal completion vs error/underflow.
