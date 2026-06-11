# Research: sources/bpf-next/sound/soc/amd/acp/acp-mach-common.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-mach-common.c`
- Purpose: central ASoC machine glue for AMD ACP I2S/PDM systems; it defines codec-specific init/hw_params/startup logic plus the two link builders `acp_sofdsp_dai_links_create()` and `acp_legacy_dai_links_create()`.
- Important symbols: `acp_quirk_table` exports DMI quirks (`QUIRK_TDM_MODE_ENABLE`, `QUIRK_REMAP_DMIC_BT`); per-codec ops/init pairs cover RT5682/RT5682S/RT1019/MAX98360A/MAX98388/NAU8825/NAU8821/DMIC; `acp_rtk_set_bias_level()` keeps BCLK alive during Realtek DAPM transitions to avoid pop noise.
- Dependencies/integration: heavily uses ASoC core APIs, codec headers, `acp_card_drvdata`, and platform CPU DAI names from `acp-mach.h`; the link builders map logical endpoints to either SOF virtual CPUs or legacy ACP platform devices and set `card->codec_conf`, `card->set_bias_level`, and `card->dai_link`.
- Risks: `acp_card_rt5682s_hw_params()` unconditionally touches `drvdata->wclk/bclk` before the `!soc_mclk` guard, which is unsafe when clocks were never acquired; `acp_card_rt5682s_ops` has no `.shutdown`, so non-`soc_mclk` clock enables may leak; many objects are file-static (`*_jack`, codec conf arrays), so the design assumes one active card shape per module instance.
- Study notes: this file is the best map of supported board topologies and slot layouts; follow `drvdata->{hs,amp,bt,dmic}_cpu_id` and `*_codec_id` branches to understand which codec logic is reachable on each platform.
