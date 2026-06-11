# Research: sources/bpf-next/sound/soc/codecs/rt711-sdw.h

Source group: `group-004317-c8dc029309a5`
Grouped report: `Docs/researches/groups/group-004317-c8dc029309a5_research.md`

## `sources/bpf-next/sound/soc/codecs/rt711-sdw.h`
Static register-default table for the RT711 SoundWire regmap cache. It is tooling-relevant because `rt711-sdw.c` seeds `REGCACHE_MAPLE` from this file, so these defaults define what gets replayed after resume and what state is assumed before hardware enumeration. Study it as a hardware baseline map: mostly SDW/HDA verb space plus selected indexed vendor registers near `0x752xxx`, with risk that stale defaults or incomplete coverage can cause regcache sync mismatches that are hard to diagnose.
