# Research: sources/bpf-next/drivers/spi/spi-sprd.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-sprd.c`
- Purpose: Spreadtrum SPI host controller driver supporting PIO and DMA, 3-wire and dual-TX modes, runtime PM, and per-transfer word delay.
- Important symbols: `struct sprd_spi` tracks mode, lengths, DMA channels, completion, and function pointers for 8/16/32-bit FIFO access; `sprd_spi_setup_transfer()` computes transfer granularity and selects accessors; `sprd_spi_txrx_bufs()` handles FIFO chunking; `sprd_spi_dma_txrx_bufs()` manages DMA plus IRQ completion.
- Dependencies/config: uses DMAengine, `dma_request_chan` with `"rx_chn"`/`"tx_chn"`, runtime PM/autosuspend, platform IRQ, three clocks (`spi`, `source`, `enable`), and OF match `sprd,sc9860-spi`.
- Integration role: exports `transfer_one`, `set_cs`, `can_dma`; DMA is used only when enabled and transfer length exceeds FIFO size.
- Risks/study notes: in `sprd_spi_probe()`, `sctlr->max_speed_hz` is set before `sprd_spi_clk_init()` populates `ss->src_clk`, so the initial limit may be derived from zero; DMA RX only guarantees full fragment multiples via DMA and drains the remainder in IRQ context, which is worth checking against controller framing rules.
