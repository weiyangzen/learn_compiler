# Research: sources/bpf-next/drivers/iio/accel/adxl372_i2c.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl372_i2c.c`
- I2C frontend for ADXL371/372.
- Important mechanics: creates an 8-bit regmap, reuses `adxl372_readable_noinc_reg()` for FIFO, looks up variant data with `i2c_get_match_data()`, and checks `ADXL372_REVID` to warn about pre-revision-3 I2C silicon.
- Integration role: the only transport-specific logic beyond regmap setup is the revision warning; everything else is delegated to `adxl372_probe()`.
- Risk/study note: the revision warning is advisory only, so broken early-revision behavior is not mitigated in code.
