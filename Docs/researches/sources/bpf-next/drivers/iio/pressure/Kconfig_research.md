# Research: sources/bpf-next/drivers/iio/pressure/Kconfig

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/Kconfig`
Purpose: build-time menu for IIO pressure/barometer drivers, defining user-visible and hidden core symbols for this directory. Important symbols/config: hidden core options such as `ABP2030PA`, `MPRLS0025PA`, and `MPL115` are selected by bus frontends; many entries pull in `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `REGMAP[_I2C/_SPI]`, or transport dependencies. Integration role: this file controls which per-bus modules and shared cores get linked from `drivers/iio/pressure/`. Risks/study notes: the split between hidden core symbols and visible bus drivers is easy to miss when tracing build products, so follow `select` edges before assuming a module is standalone.
