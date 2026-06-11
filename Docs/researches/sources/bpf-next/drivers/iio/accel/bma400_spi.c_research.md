# Research: sources/bpf-next/drivers/iio/accel/bma400_spi.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma400_spi.c`
- SPI frontend for BMA400 with a custom regmap bus.
- Important symbols: `bma400_regmap_spi_read()` handles the datasheet-mandated extra dummy byte on reads, `bma400_regmap_bus` caps raw reads at two bytes, and probe performs an early chip-ID read because the first SPI read may be garbage.
- Integration role: after the warm-up read and regmap creation, everything is delegated to `bma400_probe()`.
- Risks/study notes: the custom SPI regmap bus is ABI-relevant because read semantics differ from stock regmap-SPI; the explicit “first read may return garbage” workaround is central when debugging transport-level probe failures.
