# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_ti_amp.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_ti_amp.c`
Purpose: SoundWire TI amplifier glue, currently for `tas2783`. `asoc_sdw_ti_amp_initial_settings()` limits `%s Speaker Volume` to `TIAMP_SPK_VOLUME_0DB`, `asoc_sdw_ti_spk_rtd_init()` maps `tas2783-1..4` prefixes to `"Left Spk"`, `"Right Spk"`, `"Left Spk2"`, `"Right Spk2"` and adds DAPM routes, and `asoc_sdw_ti_amp_init()` just increments `info->amp_num` on playback links. Dependencies are standard ASoC volume/DAPM helpers; key risk is that `asoc_sdw_ti_amp_initial_settings()` returns `0` even when `snd_soc_limit_volume()` fails, so callers cannot detect a failed limit setup.
