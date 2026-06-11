# Research: sources/bpf-next/sound/soc/codecs/adau1977-i2c.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1977-i2c.c`
Purpose: I2C bus glue for ADAU1977/1978/1979 ADC family.

Important symbols/configuration: probe clones `adau1977_regmap_config`, forces 8-bit reg/value width, and forwards type from I2C match data to `adau1977_probe()`.

Dependencies/integration: relies entirely on `adau1977.c` for functional behavior. No remove hook because the core owns power/runtime paths via devres.

Risks: I2C IDs map `"adau1979"` to `ADAU1978`, which may be intentional aliasing but is worth checking if per-type behavior ever diverges.

Study notes: unlike ADAU17x1 wrappers, there is no explicit remove cleanup helper.
