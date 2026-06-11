# Research: sources/bpf-next/sound/soc/sunxi/sun8i-codec.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun8i-codec.c`
- Purpose: Digital-side ASoC codec driver for Allwinner A33/A64-class internal codecs; it manages three AIF DAIs, clocking, digital mixers/muxes, DAPM graph, runtime PM, and optional headset jack detection.
- Key symbols/config: `sun8i_codec` tracks regmap/clocks/quirks/AIF state/jack state; `sun8i_codec_set_fmt()`, `set_tdm_slot()`, `hw_params()`, and `hw_free()` coordinate per-AIF format, slot geometry, shared SYSCLK rate, and exclusive clock ownership; the DAPM graph exposes AIF1/2/3 mixers, stereo muxes, DAC/ADC supplies, and optional legacy widgets for old DTs.
- Integration/risks/study notes: Strongly coupled to the analog component through shared DAPM names (`ADCL`, `DACR`, etc.); AIF2 and AIF3 must share rate/bit-clock geometry and the code enforces that with `-EBUSY`; jack detection is a real state machine using delayed work/HBIAS timing and is the highest-risk area; `sun8i_codec_aif_event()` derives AIF index from `w->sname[3]`, which is concise but brittle if stream names ever change.
