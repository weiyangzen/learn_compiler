# Research: sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.h

Source group: `group-004316-1377d2844fa0`
Grouped report: `Docs/researches/groups/group-004316-1377d2844fa0_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.h`
- Purpose: regcache defaults for the RT711 SDCA byte regmap and MBQ regmap.
- Important symbols/config: `rt711_sdca_reg_defaults[]` for byte-addressed status/control space and `rt711_sdca_mbq_defaults[]` for vendor pages plus SDCA control values such as mute, volume, gain, and request-power-state defaults.
- Dependencies: consumed by the two regmap configs in [`rt711-sdca-sdw.c`](sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.c); address macros like `SDW_SDCA_CTL(...)` and entity IDs come from the unseen `rt711-sdca.h`.
- Integration role: provides cached reset-state expectations for both narrow and multibyte control paths, which matters for resume sync and for avoiding unnecessary bus traffic before full hardware init.
- Risks: all values are literal hardware defaults; correctness depends on the external SDCA entity/control definitions staying aligned. Because both vendor-private and SDCA-standard addresses appear here, review has to consider two address spaces at once.
- Study notes: the defaults reveal the logical control model: byte regmap for mute/state and interrupt-related space, MBQ regmap for 16-bit volumes/gains and vendor tuning blocks.
