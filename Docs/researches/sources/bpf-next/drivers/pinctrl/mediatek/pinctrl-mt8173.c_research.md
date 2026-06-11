# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8173.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8173.c`
- Purpose: legacy MT8173 pinctrl driver with explicit special pull/IES/SMT data and a custom probe wrapper around `mtk_pctrl_init`.
- Important symbols/config: `mt8173_spec_pupd` covers keypad and multiple MSDC buses; `mt8173_smt_set` and `mt8173_ies_set` enumerate per-range Schmitt/input bits; `mt8173_drv_grp` defines 3 drive classes; `mt8173_pin_drv` is the drive-strength table keyed off `DRV_BASE` plus several bus-local registers. `mt8173_pinctrl_data` sets standard legacy offsets, one `type1` pin (`135`), and EINT `ap_num = 224`.
- Dependencies/integration: uses `pinctrl-mtk-common.h`, MT8173 pin definitions from `pinctrl-mtk-mt8173.h`, the shared helpers `mtk_pctrl_spec_pull_set_samereg` and `mtk_pconf_spec_set_ies_smt_range`, and PM hooks `mtk_eint_pm_ops`. Unlike the other legacy files here, probe is `mt8173_pinctrl_probe()` calling `mtk_pctrl_init(...)` directly, and the OF match table does not carry `.data`.
- Risks: `mt8173_pin_drv` contains a duplicated `MTK_PIN_DRV_GRP(85, ...)` entry with two different register mappings, which is a concrete review risk because it is unclear from this file alone which one is intended to win. More broadly, the file mixes generic base-relative registers with per-bus direct registers (`0xc20`, `0xce0`, etc.), increasing audit complexity.
- Study notes: this file is useful for spotting divergence inside the “legacy” generation: same data-heavy style as MT8127/MT8167, but a different probe path and at least one suspicious duplicate table entry.
