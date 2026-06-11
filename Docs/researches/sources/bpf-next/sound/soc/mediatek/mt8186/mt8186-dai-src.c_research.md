# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-src.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-src.c`
- Purpose: implements two hardware SRC DAIs with rate bookkeeping, coefficient selection, ASRC parameter programming, and DAPM enable sequencing.
- Important symbols: `struct mtk_afe_src_priv` stores input (`dl_rate`) and output (`ul_rate`) rates; `get_iir_coeff()` selects hardcoded filter tables for supported downsampling pairs; `mtk_set_src_1_param()` and `mtk_set_src_2_param()` program the two ASRC register banks; `mtk_hw_src_event()` performs pre-power configuration and start/stop toggling.
- Dependencies: `regmap`, `mt8186-afe-common.h`, `mt8186-interconnection.h`, plus `mt8186_rate_transform()`.
- Integration role: exposes `HW_SRC_1` and `HW_SRC_2` DAIs to the broader graph, including hostless links in the machine driver and input routes from DL memifs, `I2S0`, and `HW_GAIN2`.
- Risks: only a limited set of `rate_in -> rate_out` pairs has coefficients; unsupported downsampling combinations fail late during DAPM power-up, not at link setup time; the block only powers when both cached rates are nonzero; the SRC1/SRC2 programming paths are near-duplicates and easy to diverge.
- Study notes: upsampling or equal-rate cases disable IIR rather than erroring. Frequency programming uses fixed hardware “mode words” from `mtk_get_src_freq_mode()`.
