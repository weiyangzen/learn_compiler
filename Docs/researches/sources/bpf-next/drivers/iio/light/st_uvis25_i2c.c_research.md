# Research: sources/bpf-next/drivers/iio/light/st_uvis25_i2c.c

Source group: `group-001955-b0c4758ff2d3`
Grouped report: `Docs/researches/groups/group-001955-b0c4758ff2d3_research.md`

## `sources/bpf-next/drivers/iio/light/st_uvis25_i2c.c`
- Purpose: Thin I2C transport wrapper for the UVIS25 core.
- Important symbols/config: `st_uvis25_i2c_regmap_config` sets 8-bit regs/vals and uses `UVIS25_I2C_AUTO_INCREMENT` for both read/write flag masks; probe just builds a regmap then delegates to `st_uvis25_probe()`.
- Dependencies/integration/risks: integrates the core with OF compatible `st,uvis25`, I2C IDs, and shared PM ops namespace; low-risk wrapper, with bus behavior concentrated in the regmap flag configuration.
