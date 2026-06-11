# Research: sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-i2s.c

Source group: `group-004365-efda45fa31a3`
Grouped report: `Docs/researches/groups/group-004365-efda45fa31a3_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8183/mt8183-dai-i2s.c`
- Purpose: MT8183 I2S DAI block, including per-port configuration, low-jitter control, MCLK routing, and shared-clock relationships across I2S ports.
- Important symbols/configuration: `struct mtk_afe_i2s_priv` caches rate, low-jitter setting, MCLK choice, shared-port linkage, and left-justified/I2S format; `mtk_dai_i2s_config()` writes `AFE_I2S_CON*`; `mt8183_dai_i2s_set_share()` links one port to another for clock sharing; DAPM widgets/supplies model enable bits, HD mode, MCLK gates, and APLL dependencies.
- Dependencies: Uses `mt8183-afe-clk.h` for APLL/MCLK control, `mt8183-interconnection.h` for mixer inputs, and `mt8183-afe-common.h` for per-device private storage.
- Integration role: This is the programmable digital serial layer used by machine-driver BE links such as `"I2S0"` through `"I2S5"`. Machine drivers call `set_fmt`, `set_sysclk`, and `mt8183_dai_i2s_set_share()` to tailor board behavior.
- Risks: `mtk_dai_i2s_config()` recurses into the shared I2S partner without cycle protection, so an accidental circular share definition would recurse indefinitely. `mtk_dai_i2s_set_sysclk()` only propagates cached MCLK data when `share_i2s_id > 0`, so a theoretical share sourced from `I2S0` would not propagate. `mtk_dai_i2s_set_fmt()` assumes `dai_priv[dai->id]` is valid once ID is accepted.
- Study notes: Low-jitter is exposed as user-visible enum controls (`I2Sx_HD_Mux`) and implemented through DAPM conditional routes to APLL widgets rather than direct per-stream imperative enable calls.
