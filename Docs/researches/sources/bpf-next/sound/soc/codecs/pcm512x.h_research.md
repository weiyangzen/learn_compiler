# Research: sources/bpf-next/sound/soc/codecs/pcm512x.h

Source group: `group-004301-01e9aa7af716`
Grouped report: `Docs/researches/groups/group-004301-01e9aa7af716_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm512x.h`
- Hardware ABI header for the PCM512x family. It defines virtual paged register addressing, register constants, field masks/shifts, GPIO/clock mux encodings, and exported core declarations.
- Important symbols: page helpers `PCM512x_VIRT_BASE/PAGE_BASE`, the register namespace (`PCM512x_RESET` … `PCM512x_FLEX_B`), clock/mute/power field masks, and `pcm512x_pm_ops`, `pcm512x_regmap`, `pcm512x_probe()`, `pcm512x_remove()`.
- Study note: the paged-address scheme here directly matches the regmap `range_cfg` in the core and is central to understanding why the wrappers can share one regmap definition across I2C and SPI.
