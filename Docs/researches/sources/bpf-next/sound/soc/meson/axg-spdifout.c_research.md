# Research: sources/bpf-next/sound/soc/meson/axg-spdifout.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-spdifout.c`
- Purpose: AXG SPDIF output DAI and component with playback controls, channel-status programming, mute, and DAPM input muxing.
- Important symbols: `axg_spdifout_sample_fmt()` programs channel mask and FIFO sample packing; `axg_spdifout_set_chsts()` writes IEC958 channel-status registers; `axg_spdifout_set_bias_level()` enables `mclk` only in `PREPARE`.
- Dependencies/integration: Standalone regmap component with `pclk` and `mclk`; ALSA controls expose gain, switch, gain-enable, and channel-mix.
- Risks/study notes: Comment notes the documented meaning of `*_SEL` bits is inverted in practice; this is a strong hardware-quirk warning. Supported PCM formats top out at `S24_LE` here even though other blocks advertise more.
