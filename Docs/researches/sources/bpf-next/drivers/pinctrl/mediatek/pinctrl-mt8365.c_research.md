# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8365.c

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8365.c`
Purpose: MT8365 pinctrl driver built on the older `pinctrl-mtk-common` framework. It defines per-pin drive groups, special pull-up/down programming rules, and irregular IES/SMT mappings, then hands those to the shared probe path.

Important symbols/configuration: `mt8365_drv_grp[]` defines three drive-strength encoding classes. `mt8365_pin_drv[]` maps each pin to a drive register offset, bit position, and group class. `mt8365_spec_pupd[]` lists pins whose PUPD/R0/R1 bits live in the same register and therefore need special handling through `mtk_pctrl_spec_pull_set_samereg`. `mt8365_ies_set[]` and `mt8365_smt_set[]` define nonuniform input-enable / Schmitt mappings. `mt8365_set_clr_mode()` is notable: unlike the generic set/clear write-only flow, it updates full R/W registers for pullen/pullsel on this SoC.

Dependencies: Uses `pinctrl-mtk-common.h`, `pinctrl-mtk-mt8365.h`, `regmap`, DT bindings `mt65xx.h`, and common helpers `mtk_pctrl_common_probe`, `mtk_pctrl_spec_pull_set_samereg`, `mtk_pconf_spec_set_ies_smt_range`. PM uses `mtk_eint_pm_ops`.

Integration role: `mt8365_pinctrl_data` is the SoC descriptor matched by `mediatek,mt8365-pinctrl`. The generic common driver consumes its offsets, special handlers, and EINT layout to expose pinmux/GPIO/pinconf.

Risks: Correctness depends on the large handcrafted tables. `mt8365_set_clr_mode()` changes the usual register access contract and is easy to overlook when debugging pull state. `type1_start = 145` and `type1_end = 145` means the secondary regmap routing window is effectively empty under the `< end` comparison in common code; if intentional it disables type1 selection, if not it is a fencepost hazard.

Study notes: Focus on how the old common layer dispatches to SoC hooks: `spec_pull_set`, `spec_ies_smt_set`, and `mt8365_set_clr_mode`. This file is a good example of the old framework compensating for irregular register layouts with callback hooks instead of per-field tables.
