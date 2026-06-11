# Research: sources/bpf-next/drivers/iio/accel/bma220_core.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma220_core.c`
- Common BMA220 core: regmap configs, raw accel/scale/filter support, triggered-buffer plumbing, IRQ handling, power/reset sequencing, PM callbacks, and exported `bma220_common_probe()`.
- Important mechanics: SPI and I2C regmaps differ because I2C register addresses are shifted (`reg_shift = -1`); `struct bma220_data` caches filter/range indexes and owns the scan buffer; direct configuration is just range plus LPF writes, with scale/frequency availability exported through static tables.
- Integration role: `bma220_init()` enables regulators, reads chip ID, powers on, and performs reset; optional IRQs create an IIO trigger whose state toggles `BMA220_INT_EN_DRDY_MSK`; the threaded buffer handler bulk-reads X/Y/Z and timestamps samples.
- Risks/study notes: `bma220_suspend()`/`resume()` fetch `dev_get_drvdata(dev)`, but this file never explicitly stores `indio_dev` in driver data; `devm_iio_triggered_buffer_setup()` logs failures but does not return immediately, so probe can continue after buffer setup failure; `bma220_read_raw()` maps regmap read failure to `-EINVAL` instead of propagating the real error.
