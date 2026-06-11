# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8516.c

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8516.c`
Purpose: MT8516 SoC pinctrl driver for the older common framework. Like MT8365, it is mostly a declarative hardware map: drive-strength groups, special pull configuration pins, and special IES/SMT bit locations.

Important symbols/configuration: `mt8516_drv_grp[]` defines the supported drive encodings. `mt8516_pin_drv[]` assigns drive register offsets and group classes to pins. `mt8516_spec_pupd[]` enumerates pins whose pull-up/down configuration must be programmed via shared-register `PUPD/R1/R0` fields. `mt8516_ies_set[]` and `mt8516_smt_set[]` map pins/ranges onto nonuniform input-enable and Schmitt control bits. `mt8516_pinctrl_data` sets base offsets for direction, pull enable/select, data in/out, pinmux, plus EINT geometry.

Dependencies: Depends on `pinctrl-mtk-common.h`, `pinctrl-mtk-mt8516.h`, DT bindings, `regmap`, and the generic probe `mtk_pctrl_common_probe`. PM again uses `mtk_eint_pm_ops`.

Integration role: Matched by `mediatek,mt8516-pinctrl`; the shared core turns this SoC metadata into pinmux, GPIO, debounce, and external interrupt support.

Risks: The drive table is sparse and non-monotonic in pin numbering, so omissions are easy to miss. `MODULE_DEVICE_TABLE(of, mt8516_pctrl_match)` is present here but not in every sibling driver, which matters for module autoload behavior. `type1_start = 125`, `type1_end = 125` has the same empty-range/fencepost caveat as MT8365 under the old common helper’s `< type1_end` check.

Study notes: Compare this file with MT8365 to see the stable old-framework shape: SoC files mostly differ in offset tables and special-pin exceptions, not control flow.
