# Research: sources/bpf-next/sound/soc/codecs/adau7118-i2c.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau7118-i2c.c`
Purpose: I2C wrapper for software-controlled ADAU7118.

Important symbols/configuration: local reg defaults and regmap config; only `ADAU7118_REG_RESET` is marked volatile; probe creates an I2C regmap and calls `adau7118_probe(dev, map, false)`.

Dependencies/integration: exports no symbols; fully delegates behavior to `adau7118.c`.

Risks: device identity registers are included in defaults but there is no explicit runtime verification here. Reset register volatility is narrowly scoped.

Study notes: unlike many wrappers, this file owns the regmap defaults/config rather than the core file.
