# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.c

Source group: `group-004368-51eae34d2f80`
Grouped report: `Docs/researches/groups/group-004368-51eae34d2f80_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-afe-clk.c`
- Purpose: MT8188 AFE clock-control implementation. It maps logical clock IDs to clock names, initializes per-PLL tuner state, exposes basic clk helpers, and sequences the main audio/A1SYS/A2SYS/APLL enable paths used by DAIs and runtime PM.
- Important symbols: `aud_clks[]` is the lookup table consumed by `devm_clk_get`; `mt8188_afe_tuner_cfgs[]` describes register/bit defaults for five APLL tuner blocks; `mt8188_afe_enable_apll_tuner()` and `mt8188_afe_disable_apll_tuner()` maintain a spinlock-protected `ref_cnt`; `mt8188_apll1_enable()`/`mt8188_apll2_enable()` perform the actual APLL domain bring-up.
- Dependencies: Linux common clock API (`clk_prepare_enable`, `clk_set_rate`, `clk_set_parent`), `regmap_update_bits`, and MT8188 register/enum definitions from `mt8188-afe-common.h`, `mt8188-reg.h`, and `mt8188-audsys-clk.h`.
- Integration role: Called from probe (`mt8188_afe_init_clock()`), runtime suspend/resume (`*_enable_reg_rw_clk`, `*_enable_main_clock`), and DAI paths such as ETDM/APLL routing. It also exports generic helpers with `EXPORT_SYMBOL_GPL`.
- Risks: `MT8188_CLK_AUD_TOP0_SPDF` exists in the enum but has no initializer in `aud_clks[]`; because `mt8188_afe_init_clock()` iterates all `MT8188_CLK_NUM` entries, that sparse hole can lead to an unexpected `devm_clk_get()` call with a null name. Tuner register descriptions exist for PLL3-PLL5, but `mt8188_afe_enable_tuner_clk()`/`disable_tuner_clk()` only support PLL1/PLL2, so those other configs are not actually usable here. Several bulk enable helpers ignore per-clock return values.
- Study notes: The rate-selection policy is simple: `rate % 8000 == 0` chooses APLL1, otherwise APLL2. Top clock-gating helpers are register-mask wrappers for `ASYS_TOP_CON`, while AFE power itself is a single bit in `AFE_DAC_CON0`.
