# Research: sources/bpf-next/sound/soc/codecs/adav801.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adav801.c`
Purpose: SPI wrapper for the ADAV80x core, branded as ADAV801.

Important symbols/configuration: probe clones `adav80x_regmap_config`, sets `read_flag_mask = 0x01`, initializes SPI regmap, and calls `adav80x_bus_probe()`.

Dependencies/integration: uses `adav80x.c` as the shared functional core.

Risks: no device-specific behavior beyond bus setup; correctness depends on the shared regmap format matching SPI framing.

Study notes: tiny transport shim only.
