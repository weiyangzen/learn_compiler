# Research: sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-i2s.c

Source group: `group-004370-da773bb22054`
Grouped report: `Docs/researches/groups/group-004370-da773bb22054_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/mt8189-dai-i2s.c`
- Purpose: ETDM/I2S DAI driver for `I2SIN0`, `I2SIN1`, `I2SOUT0`, `I2SOUT1`, and `I2SOUT4`, including MCLK/APLL routing and shared-port handling.
- Important symbols: `struct mtk_afe_i2s_priv` tracks per-port rate, shared-port linkage, and MCLK state; `get_etdm_rate()`/`get_etdm_inconn_rate()` map ALSA rates to ETDM register fields; `mtk_dai_i2s_config()` writes the ETDM IN/OUT register blocks; `mtk_dai_i2s_set_sysclk()` validates and stores requested MCLK.
- DAPM/configuration role: defines I2S output mixers, enable/cg/mclk/apll supplies, dummy muxes for unconnected ports, and conditional routes using `mtk_afe_i2s_share_connect()`, `mtk_afe_i2s_apll_connect()`, and related helpers.
- Dependencies: depends on common clock helpers for APLL and MCK control, SoC register macros, and FE names like `DL0`, `PCM_0_CAP_CH1`, `ADDA_UL_CH1`.
- Integration role: this file bridges memifs/interconnect outputs into external codec-facing serial ports. The machine driver later binds BE links such as `I2SOUT0_BE` and `I2SIN0_BE` to actual codecs and sets sysclk from stream params.
- Risks: `mtk_dai_i2s_config()` recursively configures `share_i2s_id`; if device-tree share properties form a cycle, there is no visible recursion guard. `I2SOUT4` uses `MT8189_I2SIN1_MCK` as its `mclk_id`, which may be intentional clock sharing but is worth verifying. Supported rate conversion helpers include values beyond the declared DAI rate mask, so some table entries are unused in this file.
- Study notes: focus on `mt8189_i2s_priv[]` for default topology and on `mt8189_dai_i2s_get_share()` for DT-driven port sharing overrides.
