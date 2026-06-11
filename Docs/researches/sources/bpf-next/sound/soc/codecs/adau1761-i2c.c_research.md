# Research: sources/bpf-next/sound/soc/codecs/adau1761-i2c.c

Source group: `group-004269-06f6c5db5395`
Grouped report: `Docs/researches/groups/group-004269-06f6c5db5395_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1761-i2c.c`
I2C front-end for the ADAU1361/1461/1761/1961 family: instantiates a `16-bit reg / 8-bit val` regmap, forwards variant ID to `adau1761_probe()`, and calls `adau17x1_remove()` on remove. This file is only transport/variant dispatch; the actual codec behavior is outside the provided subset.
