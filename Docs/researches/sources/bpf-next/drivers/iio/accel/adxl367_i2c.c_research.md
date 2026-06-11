# Research: sources/bpf-next/drivers/iio/accel/adxl367_i2c.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl367_i2c.c`
- I2C transport wrapper around the ADXL367 core.
- Important pieces: `adxl367_readable_noinc_reg()` marks FIFO register `0x18` as no-increment readable, `adxl367_i2c_read_fifo()` uses `regmap_noinc_read()`, and `adxl367_i2c_regmap_config` is plain 8-bit register/8-bit value regmap.
- Integration role: allocates a tiny `adxl367_i2c_state`, creates the regmap with `devm_regmap_init_i2c()`, and forwards into `adxl367_probe()` with `adxl367_i2c_ops`; OF and I2C ID tables both bind `"adi,adxl367"` / `"adxl367"`.
- Risk/study note: all FIFO transport behavior depends on regmap no-increment correctness; there is no extra bus-side locking here, so concurrency assumptions are inherited from regmap plus the core mutexing.
