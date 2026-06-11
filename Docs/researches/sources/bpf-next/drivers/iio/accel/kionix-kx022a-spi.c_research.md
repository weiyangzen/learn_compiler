# Research: sources/bpf-next/drivers/iio/accel/kionix-kx022a-spi.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/kionix-kx022a-spi.c`
SPI frontend mirroring the I2C file for KX022A/KX132/KX134-class devices. It enforces an IRQ, gets chip metadata from SPI match data, initializes SPI regmap from chip-specific config, and delegates to `kx022a_probe_internal()`. Dependencies are SPI core, regmap SPI, and the shared Kionix core/header. Integration role: transport separation is very thin; chip-specific behavior remains wholly in `kionix-kx022a.c`.
