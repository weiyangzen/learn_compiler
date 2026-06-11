# Research: sources/bpf-next/drivers/spi/spi-xcomm.c

Source group: `group-003312-7ab29a46300f`
Grouped report: `Docs/researches/groups/group-003312-7ab29a46300f_research.md`

## `sources/bpf-next/drivers/spi/spi-xcomm.c`
- Purpose: SPI master over an I2C bridge for the Analog Devices AD-FMCOMMS1-EBZ board, plus a one-line GPIO exported through gpiolib.
- Important symbols/config: command protocol bytes (`UPDATE_CONFIG`, `WRITE`, `GPIO_SET`), packed settings bits for mode/divider/length, fixed bridge clock `48 MHz`, controller-private `buf[63]` limiting transfers to 62 payload bytes.
- Transfer path: `spi_xcomm_transfer_one()` walks the message list, updates bridge config with `spi_xcomm_sync_config()`, toggles logical chip-select bits in the bridge, then does either `i2c_master_send()` for TX or `i2c_master_recv()` for RX. Driver is explicitly `SPI_CONTROLLER_HALF_DUPLEX`.
- Dependencies/integration: I2C client driver, SPI core `transfer_one_message`, optional gpiolib registration of a single output GPIO, no IRQ/DMA path.
- Risks: clock-divider bits are ORed into `settings` without first clearing `SPI_XCOMM_SETTINGS_CLOCK_DIV_MASK`, so speed changes can accumulate stale divider bits; bridge buffer size hard-limits individual transfers; no simultaneous TX/RX path exists.
- Study notes: CS lifetime is encoded in the bridge config rather than direct pin toggles, and RX transfers force a config sync with length before the I2C read because the remote endpoint needs to know how many SPI bytes to clock.
