# Research: sources/bpf-next/sound/soc/sunxi/sun8i-codec-analog.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun8i-codec-analog.c`
- Purpose: Analog-side ASoC component for Allwinner internal codecs; it contributes mixer controls, DAPM widgets/routes, and SoC-specific feature subsets, but no DAI of its own.
- Key symbols/config: Large register/bitfield block for analog controls; feature-building helpers such as `sun8i_codec_add_headphone()`, `sun8i_codec_add_linein()`, `sun8i_codec_add_lineout()`, `sun8i_codec_add_mic2()` are gated by `sun8i_codec_analog_quirks`; probe builds a PR regmap using `sun8i_adda_pr_regmap_init()` and registers `sun8i_codec_analog_cmpnt_drv`.
- Integration/risks/study notes: Depends on the separate digital codec DAPM context and explicitly comments that some links must be done at card level; `sun8i_headphone_amp_event()` sleeps `700 ms` in a DAPM event, which is important for latency/power sequencing; mixer special-casing is incomplete by the file’s own `TODO`, so non-V3s odd combinations may need review.
