# Research: sources/bpf-next/drivers/spi/spi-fsl-lpspi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-lpspi.c`
- Purpose: NXP/Freescale LPSPI driver for i.MX7ULP/i.MX93/S32G, supporting host and target modes, PIO and DMA, runtime PM, and dynamic clocking.
- Important symbols: `struct lpspi_config` captures per-transfer programming state; `fsl_lpspi_set_bitrate()` computes `CCR` and effective speed; `fsl_lpspi_prepare_message()` preconfigures controller and DMA choice; `fsl_lpspi_transfer_one()` dispatches to `fsl_lpspi_dma_transfer()` or `fsl_lpspi_pio_transfer()`.
- Dependencies: runtime PM, dual clocks (`per`/`ipg`), DMAEngine, platform IRQ, SPI target APIs.
- Integration role: full-featured SPI controller driver using standard `prepare_transfer_hardware`, `prepare_message`, `transfer_one`, and `target_abort`.
- Risks: DMA is allowed only for 1/2/4-byte words; target mode uses interruptible waits and explicit abort completion signaling. `effective_speed_hz` is derived from integer divider search and may differ from requested speed.
- Study notes: `is_only_cs1` is a device-tree quirk forcing hardware CS selection 1 regardless of logical chip select; i.MX93 limits prescaler via devtype data because of ERR051608.
