# Research: sources/bpf-next/drivers/iio/gyro/adxrs450.c

Source group: `group-001945-c3f2f35007cc`
Grouped report: `Docs/researches/groups/group-001945-c3f2f35007cc_research.md`

## `sources/bpf-next/drivers/iio/gyro/adxrs450.c`
Purpose: SPI IIO driver for ADXRS450/453 single-axis gyroscopes.
Important symbols: 32-bit command framing with parity bit generation in `adxrs450_spi_read_reg_16()`/`write_reg_16()`; `adxrs450_initial_setup()` implements a datasheet-style startup handshake and fault register check; channel table differs between 450 and 453 by presence of writable calibration bias.
Dependencies/integration: SPI direct-mode IIO only, no buffer/trigger support; probe selects channel layout from SPI ID `driver_data`.
Risks/study notes: probe registers the IIO device before running `adxrs450_initial_setup()`, so a failing startup path occurs after device registration attempt; startup response checking is strict and may be timing-sensitive.
