# Research: sources/bpf-next/drivers/mfd/twl4030-audio.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/twl4030-audio.c`
- Purpose: MFD subdriver for the TWL4030 audio block, mediating shared audio resources and spawning codec/vibra children based on platform data or DT.
- Important symbols/config: global `twl4030_audio_dev`; resource reference counting via `struct twl4030_audio_resource`; exported APIs `twl4030_audio_enable_resource()`, `twl4030_audio_disable_resource()`, `twl4030_audio_get_mclk()`.
- Dependencies: parent TWL exported I2C helpers, platform data `struct twl4030_audio_data`, MFD core, OF child detection for `"codec"` or `ti,enable-vibra`.
- Integration role: programs APLL input-frequency bits from `twl_get_hfclk_rate()`, tracks resource users for codec power/APLL, and conditionally creates `"twl4030-codec"` and `"twl4030-vibra"` child devices.
- Risks: uses a global singleton `twl4030_audio_dev`, so multiple instances are not really supported; resource enable/disable assumes parent register accesses succeed and are serialized only by a local mutex.
- Study notes: the key idea is shared-resource reference counting around common codec power rails, not audio streaming logic.
