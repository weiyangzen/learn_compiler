# Research: sources/bpf-next/sound/soc/codecs/tlv320aic3x-i2c.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x-i2c.c`
- Purpose: I2C wrapper for the older TLV320AIC3x family.
- Important symbols: `aic3x_i2c_probe()`, `aic3x_i2c_remove()`, `aic3x_i2c_id`, `aic3x_of_id`, `aic3x_i2c_driver`.
- Dependencies/integration: sets 8-bit reg/value widths on top of shared `aic3x_regmap`, then calls `aic3x_probe()` with `i2c_get_match_data(i2c)`.
- Risks: OF match entries have no `.data`, so DT-only instantiation appears to collapse all variants to driver data `0` (`AIC3X_MODEL_3X`) in the visible code; that matters because the core driver changes widgets and register accesses by model.
- Study notes: unlike the AIC32x4 wrappers, this file relies on the match-data path much more heavily for variant identity.
