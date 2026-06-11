# Research: sources/bpf-next/drivers/iio/pressure/abp2030pa_spi.c

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/abp2030pa_spi.c`
Purpose: SPI transport wrapper for the ABP2 core. Important symbols/config: `abp2_spi_xfer()` performs a full-duplex `spi_sync_transfer()` using shared `tx_buf`/`rx_buf`, and `abp2_spi_ops` reuses the same primitive for both read and write commands. Integration role: matches the same logical sensor name/compatible as I2C and passes `spi->irq` to `abp2_common_probe()`. Risks/study notes: the transport assumes the protocol’s command-and-response format fits one simultaneous transfer, so SPI framing details matter more here than in the I2C frontend.
