# Research: sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.c

Source group: `group-004303-e50aa9cdefcb`
Grouped report: `Docs/researches/groups/group-004303-e50aa9cdefcb_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.c`
- Purpose: SoundWire + SDCA smart amplifier driver for RT1017. It combines SoundWire slave lifecycle, runtime PM/regcache handling, SDCA control exposure, DAPM graph, and stream setup/teardown.
- Important symbols/configuration: `rt1017_sdca_regmap` uses 32-bit register addresses and 8-bit values with MAPLE cache; `rt1017_blind_write[]` is a large post-reset hardware bring-up script; `rt1017_sdca_read_prop()` advertises port 1 sink playback and port 2 source capture; controls expose SDCA UDMPU RX channel selection.
- Integration role: `rt1017_sdca_update_status()` triggers `rt1017_sdca_io_init()` when the SoundWire slave attaches; PCM ops add/remove the slave from SoundWire streams and program SDCA sample-rate control; DAPM events toggle SDCA power states, class-D setup, and feedback path behavior.
- Dependencies: SoundWire core (`sdw_slave`, stream APIs, runtime attach model), ASoC, regmap, runtime PM, and macros/constants from `rt1017-sdca-sdw.h`.
- Risks/study notes: initialization relies on many blind writes with no per-write verification; runtime suspend/resume correctness depends on `first_hw_init`, `hw_init`, and `slave->unattach_request`; only 44.1/48/96/192 kHz are accepted; playback/capture are fixed to one channel each.
