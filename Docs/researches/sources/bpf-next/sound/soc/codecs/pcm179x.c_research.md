# Research: sources/bpf-next/sound/soc/codecs/pcm179x.c

Source group: `group-004300-dc973502f877`
Grouped report: `Docs/researches/groups/group-004300-dc973502f877_research.md`

## `sources/bpf-next/sound/soc/codecs/pcm179x.c`
- Purpose: shared ASoC codec implementation for PCM179x DACs, providing regmap-backed format selection, mute, volume/filter/invert controls, and common component registration for both I2C and SPI transports.
- Important symbols/config: register defaults/access helpers, `pcm179x_hw_params()` mapping I2S/right-justified plus word widths to `FMT_CONTROL`, `PCM179X_ATLD_ENABLE`, `pcm179x_mute()`, exported `pcm179x_regmap_config`, `pcm179x_common_init()`, DAPM outputs `IOUTL+/−`, `IOUTR+/−`.
- Dependencies/integration: reused by both transport wrappers; no reset GPIO or clock handling here, so integration burden is mostly on machine/board wiring and control bus selection.
- Risks/study notes: only I2S and right-justified are supported in visible code; naming mixes “PCM179X” and `PCM1792A_FORMATS`, so family coverage is broader than the symbols suggest but still register-compatible by assumption.
