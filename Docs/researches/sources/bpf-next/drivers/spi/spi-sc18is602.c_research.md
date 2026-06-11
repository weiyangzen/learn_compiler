# Research: sources/bpf-next/drivers/spi/spi-sc18is602.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-sc18is602.c`

- Purpose: SPI host driver for NXP SC18IS602/602B/603 I2C-to-SPI bridge chips.
- Important symbols/configuration: fixed bridge buffer size `SC18IS602_BUFSIZ`, control-byte mode bits for CPHA/CPOL/LSB-first and clock divisors, runtime bridge state in `struct sc18is602`.
- Core flow: `sc18is602_transfer_one()` walks SPI transfers, coalesces adjacent TX-only segments into one bridge transaction, flushes on first RX / `cs_change` / end-of-message, and uses I2C send/recv plus `sc18is602_wait_ready()` polling to emulate SPI messages.
- Dependencies/integration: I2C core, SMBus byte-data write for bridge mode register, SPI controller `transfer_one_message`, optional reset GPIO, OF or platform data for `clock-frequency`.
- Integration role: each I2C message corresponds to one SPI CS assertion window, so the driver has to batch transfers carefully to preserve SPI message semantics.
- Risks: only 8-bit words are supported; maximum SPI payload per bridge transaction is small; readiness polling is coarse and based on failed I2C reads; no explicit runtime PM usage despite header includes.
- Study notes: `hw->buffer[0]` is the chip-select bitmap command byte, not payload. Read transfers are implemented by sending dummy bytes and then performing a follow-up I2C read.
