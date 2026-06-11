# Research: sources/bpf-next/sound/soc/ti/omap-twl4030.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap-twl4030.c`
Generic machine driver for OMAP + TWL4030 boards, replacing multiple older board-specific drivers. It defines HiFi and optional Voice links, picks link format dynamically in `omap_twl4030_hw_params()` based on channel count (stereo I2S vs 4ch DSP_A TDM), creates optional headset jack detection from a DT GPIO, and conditionally disables unused DAPM endpoints from platform data. Dependencies are TWL4030 codec naming, McBSP CPU DAIs, DT properties `ti,model`, `ti,mcbsp`, `ti,mcbsp-voice`, `ti,audio-routing`, `ti,jack-det-gpio`, and legacy `omap_tw4030_pdata`. Risks: `omap_twl4030_card` is static and probe mutates shared link fields/card name/num_links; behavior differs materially between DT and pdata boots; voice link silently disappears if phandle is absent. Study notes: this file is a consolidation layer, so most complexity is in configurability rather than signal processing.
