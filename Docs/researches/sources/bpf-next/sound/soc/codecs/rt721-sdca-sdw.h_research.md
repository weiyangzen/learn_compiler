# Research: sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.h

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.h`
- Purpose: cache defaults for RT721 SDCA transport register spaces.
- Important symbols: `rt721_sdca_reg_defaults[]` covers 8-bit SDCA controls and SCP-visible state; `rt721_sdca_mbq_defaults[]` covers 16-bit MBQ/vendor tuning values, channel gains, and default FU volumes.
- Configuration surface: default sample-frequency indices are `0x09` (48 kHz) for jack, mic-array, and amp converter entities; most FU mute controls start muted.
- Dependencies: consumed by the two regmap configs in `rt721-sdca-sdw.c`.
- Integration role: supplies baseline state for `REGCACHE_MAPLE` synchronization after suspend or reattach.
- Risks: many defaults are opaque silicon tuning words; visible codec init later overrides a significant subset, so cache correctness depends on those overrides being replayed in the right order.
- Study notes: the split between 8-bit SDCA controls and 16-bit MBQ defaults mirrors the split between `regmap` and `mbq_regmap` in the main codec file.
