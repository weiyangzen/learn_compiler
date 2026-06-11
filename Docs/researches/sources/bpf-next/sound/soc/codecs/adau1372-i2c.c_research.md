# Research: sources/bpf-next/sound/soc/codecs/adau1372-i2c.c

Source group: `group-004269-06f6c5db5395`
Grouped report: `Docs/researches/groups/group-004269-06f6c5db5395_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1372-i2c.c`
I2C wrapper for ADAU1372: directly builds an I2C regmap from exported `adau1372_regmap_config` and calls `adau1372_probe()`. No codec logic lives here; it is transport-only glue.
