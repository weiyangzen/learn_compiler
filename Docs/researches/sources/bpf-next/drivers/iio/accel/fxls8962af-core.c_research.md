# Research: sources/bpf-next/drivers/iio/accel/fxls8962af-core.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/fxls8962af-core.c`
Core driver for NXP FXLS8962AF/8964AF/8967AF/8974CF accelerometers, with direct reads, selectable scale/ODR, threshold events, FIFO buffering, IRQ routing, mount matrix handling, and runtime/system PM. Important symbols include dual regmap configs for I2C vs SPI, scale/frequency tables, `fxls_chip_info_table`, event/FIFO helpers, `fxls8962af_core_probe()`, and exported PM ops. Dependencies are regmap, IIO buffered/event APIs, runtime PM, regulators, fwnode IRQ lookup, and device properties like `drive-open-drain` and `wakeup-source`. Integration role: transport wrappers only supply `regmap` and IRQ; the core validates `WHO_AM_I`, resets the part, configures interrupt polarity/pin selection, optionally attaches a kfifo buffer, and registers a full-featured IIO device in namespace `IIO_FXLS8962AF`. Risks/study notes: FIFO timestamping is reconstructed between flushes; there is a visible bug in `fxls8962af_event_interrupt()` where Y/Z events use `IIO_MOD_X` in pushed event codes; and I2C on FXLS8962AF uses a per-sample FIFO read workaround for errata E3.
