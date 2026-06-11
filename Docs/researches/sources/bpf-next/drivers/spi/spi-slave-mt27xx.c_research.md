# Research: sources/bpf-next/drivers/spi/spi-slave-mt27xx.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-slave-mt27xx.c`
- Purpose: MediaTek SPI target/slave controller driver supporting FIFO transfers for small payloads and DMA for larger ones.
- Important symbols: `struct mtk_spi_slave` holds current transfer state and abort flag; compatibility data (`mt2712_compat`, `mt8195_compat`) set FIFO size and `must_rx`; `mtk_spi_slave_prepare_message()` configures CPOL/CPHA/MSB-LSB; `mtk_spi_slave_interrupt()` finalizes FIFO or DMA transfers and unmaps DMA.
- Dependencies/config: uses `spi_alloc_target()`, `target_abort`, runtime PM, DMA mapping APIs, platform IRQ, and OF compatibles `mediatek,mt2712-spi-slave` / `mediatek,mt8195-spi-slave`.
- Integration role: plugs into SPI target mode with `prepare_message`, `transfer_one`, `setup`, and target abort support; runtime PM gates the `spi` clock.
- Risks/study notes: DMA path writes `tx_dma`/`rx_dma` registers even when a direction buffer is absent, so correctness depends on controller semantics for zero/unused addresses; completion/error cleanup is split between transfer path and IRQ path, so abort and interrupt ordering are worth tracing.
