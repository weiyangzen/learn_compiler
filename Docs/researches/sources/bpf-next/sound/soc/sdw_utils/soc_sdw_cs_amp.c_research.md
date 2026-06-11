# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs_amp.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_cs_amp.c`
Purpose: speaker and feedback helpers for CS35L56 SoundWire amps. Important symbols are `CS_AMP_CHANNELS_PER_AMP`, `CS35L56_SPK_VOLUME_0DB`, `asoc_sdw_cs35l56_volume_limit()` (caps `%s Speaker Volume` via `snd_soc_limit_volume()`), `asoc_sdw_cs_spk_rtd_init()` (adds `"Speaker" <- "%prefix SPK"` routes for codec DAIs containing `cs35l56`), `asoc_sdw_cs_spk_feedback_rtd_init()` (programs TDM slot masks from channel maps), and `asoc_sdw_cs_amp_init()` (playback-only amp counting). Dependencies are ASoC DAPM, DAI lookup, channel-map iteration, and SoundWire machine metadata; notable risks are tight assumptions about `num_codecs / num_cpus`, `name_prefix` formatting, and feedback-slot allocation correctness when aggregation topology changes.
