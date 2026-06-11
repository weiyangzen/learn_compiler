# Research: sources/bpf-next/sound/soc/rockchip/rockchip_rt5645.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_rt5645.c`
- Purpose: Rockchip machine driver for boards using an RT5645/RT5650 codec on an I2S controller with headset jack detection.
- Important symbols: `rk_aif1_hw_params()` selects standard audio MCLKs and programs both CPU and codec DAIs; `rk_init()` creates headset jack/button reporting and passes the jack to `rt5645_set_jack_detect()`.
- Dependencies/integration: DT properties `rockchip,audio-codec`, `rockchip,i2s-controller`, and `rockchip,model`; depends on external RT5645 codec driver symbols.
- Integration role: Single-link machine card exposing headphone/speaker/headset/int-mic DAPM widgets and routes.
- Risks/study notes: Probe manually `of_node_put()`s phandles on failure/remove because it stores them in static dailink structures; like other machine drivers here, global card/dailink objects make multi-instance behavior questionable.
