# Research: sources/bpf-next/drivers/spi/spi-bcm2835.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm2835.c`
- Purpose: full-featured Broadcom BCM2835 SPI controller driver with polling, IRQ, and DMA paths, plus GPIO-backed CS handling and debugfs counters.
- Key symbols: `struct bcm2835_spi` tracks active transfer state, DMA descriptors, prologue bookkeeping, and usage counters; `bcm2835_spi_transfer_one()` chooses polling/IRQ/DMA based on transfer size and DMA availability; `bcm2835_spi_prepare_message()` preloads per-target CS mode; `bcm2835_dma_init()` sets up cyclic descriptors for RX-only/TX-only corner cases.
- Hardware strategy: polling for short transfers, IRQ for medium transfers, DMA for large transfers. The DMA path includes a “prologue” workaround (`bcm2835_spi_transfer_prologue()`) to handle SG entries whose first segment is not 4-byte aligned for FIFO/DMA width constraints.
- Dependencies/integration: SPI core, DMA engine, DT register address extraction for DMA slave config, GPIO descriptors, platform clock/IRQ, debugfs. The driver registers `handle_err`, `max_transfer_size`, and can dynamically fall back if DMA setup fails.
- Risks: a lot of behavior is driven by hardware errata/workarounds, including writable `DONE`, garbled FIFO contents when toggling DMA mode, and RX-only DMA overfilling TX FIFO after completion. Native CS support is partially replaced with a GPIO lookup hack, which is explicitly described as a compatibility workaround.
- Study notes: the most instructive parts are the DMA prologue/undo logic and the split completion model: RX DMA callback completes bidirectional/RX-only transfers, TX DMA callback completes TX-only transfers after actively draining RX side effects.
