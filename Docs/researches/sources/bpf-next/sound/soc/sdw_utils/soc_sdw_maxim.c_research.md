# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_maxim.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_maxim.c`
Purpose: helpers for Maxim speaker codecs, mainly MAX98363/MAX98373. `maxim_part_id` is global state used by `asoc_sdw_maxim_init()` to pick behavior: MAX98363 keeps default ops, MAX98373 installs `max_98373_sdw_ops` plus a card `late_probe` that disables `"Left Spk"`/`"Right Spk"` pins after boot; `asoc_sdw_mx8373_prepare()` and `_hw_free()` wrap generic SoundWire stream helpers and toggle speaker pins around playback. Dependencies are ASoC ops, DAPM pin control, and the common `asoc_sdw_*` wrappers; risks are the global mutable `maxim_part_id`, global mutation of `codec_card_late_probe`, and `asoc_sdw_mx8373_enable_spk_pin()` effectively swallowing pin-operation failures by always returning `0`.
