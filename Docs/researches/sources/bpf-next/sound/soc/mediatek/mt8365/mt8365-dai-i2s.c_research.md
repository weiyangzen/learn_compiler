# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-i2s.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-i2s.c`
- Purpose: MT8365 ASoC DAI implementation for primary I2S and 2nd I2S, including clocking, format setup, DAPM widgets/routes, and a small ASRC path for slave-mode 2nd I2S capture.
- Important symbols: `struct mtk_afe_i2s_priv` holds per-port wiring/clocks/register offsets; `mt8365_i2s_priv[]` maps SoC-specific IDs; `get_iir_coef()` selects hard-coded ASRC IIR tables; `mt8365_dai_i2s_startup/prepare/shutdown()` manage clocks/register programming; `mt8365_afe_2nd_i2s_set_fmt()` stores BE format state in `be->fmt_mode`.
- Dependencies/integration: Uses `regmap`, ALSA SoC DAI ops, MT8365 helpers from `mt8365-afe-clk.h` / `mt8365-afe-common.h`, and register/bit definitions from the MT8365 register layer. It registers DAIs, DAPM widgets/routes, and private per-DAI state via `mt8365_dai_i2s_register()`.
- Risks/study notes: `mt8365_dai_set_config()` uses `config_val_in` in the output path, which looks asymmetric against `config_val_out`; verify intent. `get_iir_coef()` has explicit matrix markers for `IIR_RATIOVER` / `IIR_INV_COEF` but leaves those cases empty, so unsupported conversions silently disable IIR. `i2s_out_on_ref_cnt` underflow is clamped after decrement, but transient negatives indicate callers are not strictly paired.
