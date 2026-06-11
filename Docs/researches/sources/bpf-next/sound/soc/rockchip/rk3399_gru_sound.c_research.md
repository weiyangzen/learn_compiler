# Research: sources/bpf-next/sound/soc/rockchip/rk3399_gru_sound.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rk3399_gru_sound.c`
- Purpose: Flexible RK3399 Gru machine driver that instantiates multiple dai_links dynamically based on codec nodes present in DT: DP, DA7219, DMIC, MAX98357A, RT5514, and RT5514 DSP.
- Important symbols: `rockchip_dais[]` is the template link table; `rockchip_sound_of_parse_dais()` selects links/routes by codec compatibility and CPU phandles; per-codec `*_hw_params()` routines manage MCLK/sysclk/PLL policy.
- Dependencies/integration: Uses codec-specific APIs from `da7219.h` and `rt5514.h`, DT properties `rockchip,cpu`, `rockchip,codec`, and optional `dmic-wakeup-delay-ms`.
- Integration role: Builds one `snd_soc_card` at probe, adds DAPM widgets/routes matching detected codecs, and initializes headset/DP jack detection where relevant.
- Risks/study notes: Uses shared static `rockchip_sound_card` and global jack objects; `rockchip_sound_codec_node_match()` additionally checks bus type for RT5514 to distinguish I2C codec vs SPI DSP node; missing phandle cleanup is acceptable with OF core ownership here but static mutable templates deserve attention.
