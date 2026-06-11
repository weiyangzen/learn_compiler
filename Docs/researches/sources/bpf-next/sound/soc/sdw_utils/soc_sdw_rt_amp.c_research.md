# Research: sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_amp.c

Source group: `group-004384-f0f1c0567b0b`
Grouped report: `Docs/researches/groups/group-004384-f0f1c0567b0b_research.md`

## `sources/bpf-next/sound/soc/sdw_utils/soc_sdw_rt_amp.c`
Purpose: Realtek amplifier helpers for RT1308/1316/1318/1320, including vendor tuning data injection. Important symbols are the DMI-based `rt_amp_platform_data`, `rt_amp_add_device_props()` which adds `realtek,bq-params` and count properties as software nodes, route tables selected by `get_codec_name_and_route()`, `asoc_sdw_rt_amp_spk_rtd_init()` for speaker DAPM routes, `rt1308_i2s_hw_params()` and exported `soc_sdw_rt1308_i2s_ops`, plus `asoc_sdw_rt_amp_init()/exit()` for slave-device lifecycle. Risks: `rt_amp_add_device_props()` fills a fixed-size local `params` buffer only up to `bq_params_cnt` then exports the whole array length via `PROPERTY_ENTRY_U8_ARRAY`, unknown codec names silently fall through to `rt1320_map`, and BQ properties are only installed when `info->amp_num == 2`, so single-amp cases will not get this platform data.
