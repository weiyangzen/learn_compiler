# Research: sources/bpf-next/drivers/spi/spi-rzv2m-csi.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rzv2m-csi.c`

- Purpose: Renesas RZ/V2M CSI-based SPI controller driver, PIO-only in this file, supporting host and target modes with FIFO-trigger-driven transfers.
- Important symbols/configuration: CSI register block (`CSI_MODE`, `CSI_CLKSEL`, `CSI_CNT`, FIFO windows), FIFO size constants, error flags (`UNDERRUN_ERROR`, `OVERFLOW_ERROR`, timeout bits), state in `struct rzv2m_csi_priv`.
- Core flow: `rzv2m_csi_setup()` configures role/polarity/order/optional SS pin and performs software reset; `rzv2m_csi_transfer_one()` sets transfer mode and clock then runs `rzv2m_csi_pio_transfer()`, which chunks transfers into power-of-two FIFO-triggered batches.
- Dependencies/integration: SPI core generic transfer hooks, wait queues and IRQ completion style, clock/reset frameworks, DT property `spi-slave` and optional `renesas,csi-no-ss`.
- Integration role: uses CSI FIFO trigger levels as the pacing primitive instead of byte-by-byte polling; target abort wakes the waiter and terminates with `-EINTR`.
- Risks: only 8- and 16-bit words are supported; the driver manually writes FIFO level display registers to zero before transfer, assuming that is a valid way to clear state; no DMA path is present despite FIFO-based hardware.
- Study notes: the transfer granularity logic in `rzv2m_csi_calc_current_transfer()` is central. It deliberately limits full-duplex chunks to half FIFO depth to reduce overflow risk.
