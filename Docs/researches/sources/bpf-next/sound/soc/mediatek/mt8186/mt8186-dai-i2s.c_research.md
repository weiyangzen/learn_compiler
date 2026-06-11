# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-i2s.c

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-dai-i2s.c`
- Purpose: implements `CONNSYS_I2S` plus four regular I2S DAIs, including low-jitter selection, MCLK/APLL management, DAPM routing, loopback muxes, and shared-clock support.
- Important symbols: `struct mtk_afe_i2s_priv` caches per-port rate, low-jitter flag, shared-port ID, and MCLK/APLL settings; `mtk_dai_i2s_config()` programs `AFE_I2S_CON*`; `mtk_dai_i2s_set_sysclk()` validates requested MCLK against the chosen APLL and stores the result; `mt8186_dai_i2s_set_share()` exports clock sharing setup to machine drivers.
- Dependencies: `mt8186-afe-clk.h`, `mt8186-afe-gpio.h`, `mt8186-afe-common.h`, `mt8186-interconnection.h`, `regmap`, PCM format helpers. It also depends on helper functions such as `mt8186_rate_transform()`, `mt8186_get_apll_by_rate()`, `mt8186_mck_enable()`, and GPIO mux requests.
- Integration role: this is the main digital serial-audio routing layer for MT8186. The machine driver later uses it to share `I2S1 -> I2S0` and `I2S2 -> I2S3`, and to drive headset/HDMI links.
- Risks: several DAPM decisions depend on software-cached fields (`rate`, `mclk_rate`, `low_jitter_en`) being set before routes power up; `share_i2s_id` recursion in `mtk_dai_i2s_config()` has no cycle guard; `set_sysclk()` only mirrors to the shared port when `share_i2s_id > 0`, which is asymmetric; many register writes use opaque masks like `0xffffeffa`.
- Study notes: `CONNSYS_I2S` is special-cased with ASRC calibration programming and trigger-time enable/disable; the low-jitter kcontrols only update private state, while actual HD clock paths are realized through conditional DAPM routes.
