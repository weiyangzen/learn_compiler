# Research: sources/bpf-next/sound/soc/codecs/adau1761-spi.c

Source group: `group-004269-06f6c5db5395`
Grouped report: `Docs/researches/groups/group-004269-06f6c5db5395_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1761-spi.c`
SPI front-end for the same ADAU17x1 family: performs the three-read SPI-mode switch, builds a `24-bit reg / 8-bit val` regmap, passes variant ID into `adau1761_probe()`, and delegates teardown to `adau17x1_remove()`. Study note: the bus-specific mode-switch and register-width difference are the only visible implementation details here.
