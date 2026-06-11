# Research: sources/bpf-next/sound/soc/codecs/adav803.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adav803.c`
Purpose: I2C wrapper for the ADAV80x core, branded as ADAV803.

Important symbols/configuration: probe directly initializes an I2C regmap from shared `adav80x_regmap_config` and calls `adav80x_bus_probe()`.

Dependencies/integration: pairs with `adav80x.c` and `adav80x.h`.

Risks: same as `adav801.c`, but on I2C.

Study notes: ADAV801 and ADAV803 differ only by transport in this subset.
