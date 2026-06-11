# Research: sources/bpf-next/sound/soc/codecs/src4xxx-i2c.c

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/src4xxx-i2c.c`
- Purpose: transport wrapper that binds TI SRC4392-class devices over I2C and hands a regmap to the shared SRC4XXX core.
- Important symbols/config: `src4xxx_i2c_probe()` calls `src4xxx_probe()` with `devm_regmap_init_i2c()` and `src4xxx_regmap_config`; ID/OF matches are `"src4392"` / `"ti,src4392"`.
- Dependencies/integration/risks/study notes: all policy lives in `src4xxx.c`/`.h`; this file only wires bus discovery to the common codec logic. Review it together with the core to understand probe sequencing.
