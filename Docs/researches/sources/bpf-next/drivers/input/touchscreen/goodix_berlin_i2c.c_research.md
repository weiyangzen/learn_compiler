# Research: sources/bpf-next/drivers/input/touchscreen/goodix_berlin_i2c.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_i2c.c`
- Purpose: thin I2C transport wrapper for Berlin devices.
- Important symbols: `goodix_berlin_i2c_regmap_conf` uses 32-bit registers and bounded raw transfer sizes; `gt9916_data` selects revision-D address layout; probe delegates to `goodix_berlin_probe()`.
- Dependencies/integration: binds `goodix,gt9916` over I2C, installs shared PM ops and Berlin sysfs groups.
- Risks/study notes: vendor/product IDs in `input_id` are intentionally left unset; only one chip/revision mapping is present here.
