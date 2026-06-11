# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-cci.c

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-cci.c`
Purpose: provides small helper APIs for MIPI CCI register access on top of regmap. Important symbols are `cci_read()`, `cci_write()`, `cci_update_bits()`, `cci_multi_reg_write()`, and `devm_cci_regmap_init_i2c()` behind `CONFIG_V4L2_CCI_I2C`. Dependencies are regmap, unaligned endian helpers, and the CCI register-encoding macros/types from `<media/v4l2-cci.h>`. Integration role: this is a reusable utility layer for sensor/subdevice drivers that want encoded register width/endian semantics without open-coding bulk regmap access. Risks/study notes: only widths 1/2/3/4/8 are accepted, the optional `err` accumulator short-circuits subsequent operations, and the I2C regmap helper disables regmap locking, so callers must understand their own serialization model.
