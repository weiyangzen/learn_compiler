# Research: sources/bpf-next/sound/soc/codecs/tlv320aic32x4-clk.c

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4-clk.c`
- Purpose: implements a Linux common-clock tree for TLV320AIC32x4/TAS2505 family parts, exposing PLL, codec input mux, ADC/DAC dividers, and BCLK divider as `clk_hw` instances backed by regmap.
- Important symbols: `struct clk_aic32x4`, `struct clk_aic32x4_pll_muldiv`, `struct aic32x4_clkdesc`, `aic32x4_clkdesc_array`, PLL helpers (`clk_aic32x4_pll_*`), divider helpers (`clk_aic32x4_div_*`), and exported `aic32x4_register_clocks()`.
- Dependencies/integration: depends on `regmap`, common clock framework, and register definitions from `tlv320aic32x4.h`; core codec code later fetches clocks by the registered names (`pll`, `codec_clkin`, `ndac`, `mdac`, `nadc`, `madc`, `bdiv`).
- Risks: `clk_aic32x4_pll_get_parent()` reads `AIC32X4_PLLPR` while `set_parent()` writes `AIC32X4_CLKMUX`, so parent reporting appears inconsistent with programming; `aic32x4_register_clocks()` ignores per-clock registration failures and always returns `0`; divider encoding relies on the implicit hardware convention that `0` means divide-by-128.
- Study notes: the clock tree is purely software-described here rather than DT-described; the registration-time parent override for `mclk_name` preserves older DT behavior.
