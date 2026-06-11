# Research: sources/bpf-next/drivers/spi/spi-uniphier.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-uniphier.c`
- Purpose: platform SPI master for Socionext UniPhier SSI, supporting polling, IRQ-driven, and DMA-driven transfers with runtime selection by transfer size and DMA availability.
- Important symbols/config: `struct uniphier_spi_priv`, SSI register blocks (`SSI_CTL`, `SSI_CKS`, `SSI_TXWDS`, `SSI_FPS`, `SSI_SR`, `SSI_IE/IS/IC`, `SSI_FC`), helpers for mode/baud/word size, `bytes_per_word()`, FIFO depth `8`, poll timeout `200us`, transfer timeout `2000ms`.
- Transfer path: `uniphier_spi_transfer_one()` calls `uniphier_spi_setup_transfer()` then chooses DMA (`uniphier_spi_transfer_one_dma()`), IRQ (`..._irq()`), or polling (`..._poll()`). IRQ handler drains RX FIFO and refills TX FIFO; DMA callbacks finalize once TX and RX channels both finish.
- Dependencies/integration: SPI core `transfer_one` API, platform IRQ/clock/resource helpers, optional `dma_tx`/`dma_rx` channels named `"tx"`/`"rx"`, OF match `"socionext,uniphier-scssi"`.
- Risks: DMA eligibility depends on controller state cached in `priv->bits_per_word`, so ordering around `setup_transfer()` matters; CS polarity and manual CS control are multiplexed through `SSI_FPS`, so mode handling is easy to get wrong during changes; the driver caches mode/word-size/speed and only rewrites registers on change, so debugging mismatches requires watching `is_save_param`.
- Study notes: good example of a modern SPI master using `transfer_one`, `prepare/unprepare_transfer_hardware`, `handle_err`, and mixed poll/IRQ/DMA paths without a separate message queue worker.
