# Research: sources/bpf-next/drivers/spi/spi-fsl-dspi.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-fsl-dspi.c`
- Purpose: major Freescale/NXP DSPI controller driver supporting both XSPI/FIFO mode and DMA mode, including target mode on some SoCs.
- Important symbols: `struct fsl_dspi_devtype_data` selects transfer mode, FIFO size, and regmap layout; `dspi_setup_accel()` chooses packed transfer width conversions; `dspi_transfer_one_message()` handles chip-select semantics and dispatches to DMA or FIFO/IRQ/poll; DMA helpers build 32-bit PUSHR payloads.
- Dependencies: regmap, DMAEngine, clocks, platform IRQs, GPIO CS descriptors, SPI core/target APIs.
- Integration role: standalone DSPI controller with rich SoC match table, special handling for XSPI-capable parts and S32G variants.
- Risks: transfer packing is subtle: 8-bit or 16-bit logical words can be packed into 16/32-bit hardware words, changing CTAR/CTARE and host/device conversion callbacks. DMA mode always uses 32-bit DMA words containing command+data layout, so logical framing must match that abstraction.
- Study notes: `SPI_MCR_MTFE` is toggled as a performance/clocking quirk for S32G over 25 MHz; controller can run with IRQ or pure polling if no IRQ is available.
