# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8183.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8183.c`
- Purpose: MT8183 pinctrl driver built on the newer “Paris” framework, where per-register access is described through `mtk_pin_field_calc` tables instead of fixed legacy offsets plus ad hoc helpers.
- Important symbols/config: `PIN_FIELD_BASE` / `PINS_FIELD_BASE` expand to `PIN_FIELD_CALC` entries over multiple register bases. The major tables are `mt8183_pin_*_range[]` for mode, dir, di/do, IES, SMT, pull enable/select, drive strength, `pupd`, `r0`, `r1`, and advanced drive fields (`DRV_EN`, `DRV_E0`, `DRV_E1`). `mt8183_reg_cals` indexes them by `PINCTRL_PIN_REG_*`. `mt8183_data` installs combo bias, rev1 drive, advanced pull, and advanced drive callbacks.
- Dependencies/integration: depends on `pinctrl-paris.h` plus SoC pin definitions from `pinctrl-mtk-mt8183.h`. Multi-base register addressing is named through `mt8183_pinctrl_register_base_names[]` (`iocfg0`..`iocfg8`). OF integration is `"mediatek,mt8183-pinctrl"` and probe is `mtk_paris_pinctrl_probe`.
- Risks: correctness is entirely encoded in very large field tables across 9 register bases; any wrong base index, bit start, or width silently targets the wrong hardware field. The advanced-drive fields only exist for small subsets of pins, so feature coverage is intentionally nonuniform and easy to mis-assume.
- Study notes: this is the transition point from legacy per-SoC glue code to the Paris declarative model. Read `mt8183_reg_cals` and `mt8183_data` first, then drop into individual `*_range` arrays only for the feature under study.
