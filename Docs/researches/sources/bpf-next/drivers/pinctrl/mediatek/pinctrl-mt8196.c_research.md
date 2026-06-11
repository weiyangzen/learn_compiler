# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8196.c

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8196.c`
Purpose: MT8196 SoC pinctrl driver using the newer `pinctrl-paris` / common-v2 style. The file is almost entirely SoC data tables describing how 271 pins map onto register fields for mode, direction, input/output, Schmitt trigger, input enable, pull control, drive strength, advanced drive, and resistance selection, then exposes that data through a `platform_driver`.

Important symbols/configuration: `PIN_FIELD_BASE`/`PINS_FIELD_BASE` wrap `PIN_FIELD_CALC`; the major tables are `mt8196_pin_*_range[]`, collected into `mt8196_reg_cals[PINCTRL_PIN_REG_MAX]`. `mt8196_pull_type[]` is critical because it selects per-pin bias semantics among plain PU/PD, PUPD+R0/R1, and PU/PD+RSEL variants. `mt8196_pin_rsel_val_range[]` maps RSEL indices to explicit pull-up/pull-down resistances. `mt8196_data` wires everything together, notably `base_names`, `eint_hw`, `pin_rsel`, `bias_set_combo/get_combo`, `drive_set/get_rev1`, and raw advanced-drive ops.

Dependencies: Includes `pinctrl-mtk-mt8196.h` for pin descriptors / EINT pin data and `pinctrl-paris.h` plus the common-v2 infrastructure for register lookup and config callbacks. Probe path depends on `mtk_paris_pinctrl_probe` and PM hooks `mtk_paris_pinctrl_pm_ops`.

Integration role: This is the MT8196 SoC-specific backend consumed by the generic MediaTek pinctrl core. Device tree matches `mediatek,mt8196-pinctrl`; runtime behavior is driven by the register-field tables rather than custom logic.

Risks: The file is data-heavy and error-prone. Duplicate or unexpected mappings are visible in places, for example repeated SMT entries over multiple pins sharing identical bits and mixed fixed/non-fixed field semantics; any bad pin/base/bit tuple silently misprograms hardware. `mt8196_pull_type[]` must stay consistent with the presence of corresponding `PUPD/R0/R1/PU/PD/RSEL` tables or combo bias operations will fail or misreport state.

Study notes: Read this alongside the common-v2 lookup path: `mtk_hw_pin_field_lookup()`, `mtk_pinconf_bias_set_combo()`, and `mtk_pinconf_drive_set_rev1()`. The most important mental model is that this file does not implement policy; it declares register topology for the generic helpers.
