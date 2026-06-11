# Research: sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-i2c.c

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/solomon/ssd130x-i2c.c`
Purpose: I2C transport glue for the SSD130X core. Important symbols are the OF match table to `ssd130x_variants`, `devm_regmap_init_i2c`, and pass-through `ssd130x_probe/remove/shutdown`; dependencies are I2C, regmap, and `ssd130x.h`, and the integration role is thin binding. Study note: deprecated compatible strings are preserved, so DT ABI compatibility is explicit.
