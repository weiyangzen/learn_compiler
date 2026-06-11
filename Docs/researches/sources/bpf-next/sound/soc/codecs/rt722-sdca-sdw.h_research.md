# Research: sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.h

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.h`
- Purpose: regcache defaults for the RT722 SDCA mixed-width regmap.
- Important symbols: `rt722_sdca_reg_defaults[]` seeds SDCA FU mute/volume controls, PDE requested power states, sample-frequency indices, and several vendor float/tuning registers.
- Configuration surface: defaults start most paths muted, set converter sample-frequency indices to `0x09` (48 kHz), and preload vendor control words like `0x200003c`, `0x6100000`, and `0x6100055`.
- Dependencies: consumed by `rt722_sdca_regmap` in the SoundWire transport file.
- Integration role: baseline cache state for reattach/resume replay.
- Risks: visible codec init later branches on `hw_vid` and function-status bits, so these defaults are not sufficient by themselves to describe final runtime state.
- Study notes: because the RT722 regmap mixes 8-bit and 16-bit accesses, these defaults also rely on the size classifier in `rt722_sdca_mbq_size()` being correct.
