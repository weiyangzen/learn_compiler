# Research: sources/bpf-next/sound/soc/codecs/adau1781-i2c.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1781-i2c.c`
Purpose: I2C transport wrapper for ADAU1381/ADAU1781.

Important symbols/configuration: `adau1781_i2c_probe()` clones `adau1781_regmap_config`, forces `8-bit` values and `16-bit` register addresses, initializes regmap with `devm_regmap_init_i2c()`, and passes match data as `enum adau17x1_type` to `adau1781_probe()`. `adau1781_i2c_remove()` calls `adau17x1_remove()`.

Dependencies/integration: depends on `adau1781.h` for the core probe/config and on the common `adau17x1_remove()`. Device matching is via legacy `i2c_device_id` and optional OF compatibles.

Risks: no explicit regmap error check here because `adau1781_probe()` handles `IS_ERR(regmap)`. Match-data correctness matters because the type selects firmware and behavior.

Study notes: standard kernel pattern for keeping transport code tiny and stateless.
