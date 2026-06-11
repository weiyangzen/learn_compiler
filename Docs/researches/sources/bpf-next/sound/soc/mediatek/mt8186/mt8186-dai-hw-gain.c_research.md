# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hw-gain.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-hw-gain.c`
- Purpose: registers two hardware-gain DAIs (`HW Gain 1`, `HW Gain 2`) with ALSA controls, DAPM widgets, and interconnect routes.
- Important symbols: `mtk_hw_gain_event()` resets current and target gain to zero on `SND_SOC_DAPM_PRE_PMU` so the block ramps from silence; `mtk_dai_gain_hw_params()` programs rate and `sample per step`; `mt8186_dai_hw_gain_register()` publishes the DAI bundle into `afe->sub_dais`.
- Dependencies: `regmap`, `mt8186-afe-common.h` for register/DAI IDs and helper APIs, `mt8186-interconnection.h` for matrix input bit positions.
- Integration role: exposes two symmetric playback/capture DAIs and volume controls (`HW Gain 1 Volume`, `HW Gain 2 Volume`) that other routes can feed from or consume.
- Risks: gain2 setup reuses `GAIN1_*`/`AFE_GAIN1_CUR_MASK_SFT` macros, which works only if both hardware blocks stay layout-compatible; `sample per step` uses hardcoded magic values (`0x40` vs `0x0`); widget-name string matching is part of control flow.
