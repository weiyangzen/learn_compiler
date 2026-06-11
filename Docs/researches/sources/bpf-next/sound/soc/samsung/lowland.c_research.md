# Research: sources/bpf-next/sound/soc/samsung/lowland.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/lowland.c`
Purpose: Lowland machine driver connecting Samsung I2S to WM5100 main codec, WM1250 baseband, and WM9081 sub-speaker path. Key symbols: `lowland_wm5100_init()`, `lowland_wm9081_init()`, `lowland_dai[]`, `lowland_codec_conf[]`, and basic DAPM controls/routes. Dependencies/integration: uses fixed clock rates (`MCLK1_RATE`, `CLKOUT_RATE`), Wolfson codec sysclk APIs, codec-conf prefixing for the WM9081 “Sub” instance, and WM5100 headset detection. Risks/study notes: link endpoints are mostly hardcoded device names rather than DT-derived nodes, so it is less flexible than newer machine drivers.
