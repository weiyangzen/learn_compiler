# Research: sources/bpf-next/drivers/spi/spi-bcm2835aux.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bcm2835aux.c`
- Purpose: driver for the BCM2835 auxiliary SPI block, using a simpler FIFO model and only polling/IRQ transfer modes.
- Key symbols: `struct bcm2835aux_spi` holds register base, clock/IRQ, cached CNTL register values, transfer pointers/counts, pending byte count, and debugfs counters. `bcm2835aux_spi_transfer_one()` computes clock divisor and chooses polling vs IRQ. `bcm2835aux_spi_transfer_helper()` is the shared FIFO read/write engine.
- Transfer model: the controller uses variable-width FIFO writes of up to 3 bytes at a time via `BCM2835_AUX_SPI_IO`/`TXHOLD`, with `pending` tracking outstanding bytes not yet read back. `prepare_message()` precomputes polarity/sample configuration, and `unprepare_message()` hard-resets the block.
- Dependencies/integration: SPI core, platform clock/IRQ, DT match, debugfs. The driver advertises GPIO-descriptor CS support and only exposes one native CS for legacy DT fallback.
- Risks: native chip select is explicitly unreliable and unsupported beyond CS0. The driver does not advertise `SPI_CPHA`, and its mode handling is limited compared with the main BCM2835 driver. No DMA path exists, so long transfers are interrupt-driven only.
- Study notes: compared with `spi-bcm2835.c`, this is the leaner sibling: simpler hardware programming, smaller FIFO chunks, fewer features, and stronger assumptions about CS handling via GPIO.
