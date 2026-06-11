# Research: sources/bpf-next/drivers/iio/accel/kxsd9-spi.c

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/kxsd9-spi.c`
Purpose: SPI transport wrapper for the Kionix KXSD9 IIO accelerometer core.

- `kxsd9_spi_probe()` forces `SPI_MODE_0`, builds an 8-bit/8-bit regmap with `.max_register = 0x0e`, then delegates to `kxsd9_common_probe()` with the SPI device ID name.
- `kxsd9_spi_remove()` is transport-thin and forwards teardown to `kxsd9_common_remove()`.
- Integration points: `spi_device_id`, OF match table (`"kionix,kxsd9"`), and PM hooks via `pm_ptr(&kxsd9_dev_pm_ops)`.
- Dependencies: Linux SPI core, regmap SPI backend, exported core symbols from `kxsd9.c`/`kxsd9.h`.
- Risk: probe dereferences `spi_get_device_id(spi)->name`; OF-only probe paths depend on that being populated by core matching behavior.
- Study note: this file contains no sensor semantics; all runtime PM, buffering, scaling, and channel handling live in the shared core.
