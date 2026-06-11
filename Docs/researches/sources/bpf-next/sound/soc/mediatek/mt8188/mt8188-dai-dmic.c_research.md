# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-dmic.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-dai-dmic.c`
- Purpose: implements the digital microphone capture DAI, including DMIC array routing, IIR coefficient programming, optional per-DMIC hardware gain, hi-res clock gating, and DAPM-controlled start/stop sequencing.
- Important symbols: `struct mtk_dai_dmic_priv` caches gain-enable bits, requested channel count, and hi-res requirement; `mtk_dai_dmic_iir_coeff_reg_defaults[]` is the built-in filter table; `mtk_dai_dmic_hw_params()` derives rate mode, configures all active DMIC blocks, and stores channel count; `mtk_dmic_event()` handles FIFO reset, source enable, clock enable, and teardown.
- Dependencies: regmap, ALSA SoC/DAPM, shared clock helpers, and numerous DMIC register bit macros from `mt8188-reg.h`.
- Integration role: registered as the `"DMIC"` capture DAI; routes captured data into mixers `I004`-`I011`, which then feed memif capture paths defined elsewhere.
- Risks: power-event handlers assume `dmic_priv->channels` has already been populated by `hw_params`; otherwise they return `-EINVAL`. Hardware-gain controls are keyed by hard-coded control-name string comparisons. Hi-res mode enables all four `aud_dmic_hires*` gates whenever the stream rate is 96 kHz.
- Study notes: channel count maps to DMIC block count in coarse 2-channel steps (`1->DMIC0`, `2->DMIC1`, `3->DMIC2`, `4+->DMIC3`), and the event code iterates downward from that computed highest active block.
