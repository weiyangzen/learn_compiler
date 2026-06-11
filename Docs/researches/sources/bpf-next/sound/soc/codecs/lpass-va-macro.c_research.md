# Research: sources/bpf-next/sound/soc/codecs/lpass-va-macro.c

Source group: `group-004290-c233919e6709`
Grouped report: `Docs/researches/groups/group-004290-c233919e6709_research.md`

## `sources/bpf-next/sound/soc/codecs/lpass-va-macro.c`
- Purpose: ASoC driver for the LPASS VA macro, focused on voice-assistant/low-power capture. It exposes 3 capture DAIs, 4 active decimator widgets, DMIC clock fanout/reference counting, and optional SoundWire-mic support depending on SoC generation.
- Important symbols/config: `struct va_macro` tracks active channels, per-pair DMIC clock state, clock topology, and `dec_mode[]`. `va_regmap_config` and `va_defaults` define the MMIO model. `va_dmic_clk_enable()` is the core shared-clock arbiter for DMIC pairs. `va_macro_validate_dmic_sample_rate()` converts DT `qcom,dmic-sample-rate` into `VA_MACRO_CLK_DIV_*`. `va_macro_set_lpass_codec_version()` reads hardware IDs when SoC match data does not hardcode a version.
- Dependencies: ALSA SoC DAPM/DAI/control APIs, regmap/clk/runtime PM, DT property parsing, and LPASS shared helpers from `lpass-macro-common.h`. It also publishes an `fsgen` output clock via `devm_of_clk_add_hw_provider()` and later consumes it back through `devm_clk_hw_get_clk()`.
- Integration role: Probe builds the regmap, derives platform behavior from `va_macro_data` (`has_swr_master`, `has_npl_clk`, optional fixed codec version), validates DMIC sample rate, enables core clocks, optionally resets the SWR master, registers DAIs/component, and exports the fsgen gate. DAPM routes connect capture DAIs to either on-macro DMICs or SWR mic inputs.
- Risks: `VA_MACRO_DEC_MAX` is 8, mixer controls expose `DEC0..DEC7`, and active-channel iteration uses that 8-bit mask, but only `VA_MACRO_NUM_DECIMATORS`/DAPM widgets cover `DEC0..DEC3`; `DEC4..DEC7` look like dead or mismatched control surface. `va_macro_hw_params()` handles `384000` while each DAI advertises max `192000`. `va_macro_tx_mixer_put()` increments/decrements `active_ch_cnt` without dedup or underflow checks, unlike the TX macro’s stricter active-decimator tracking.
- Study notes: The most useful path to follow is `va_macro_probe()` -> `va_macro_register_fsgen_output()` -> `va_macro_mclk_event()` -> `fsgen_gate_ops`. That shows how this driver uses a registered clock as both an exported clock provider and a DAPM-managed enable point.
