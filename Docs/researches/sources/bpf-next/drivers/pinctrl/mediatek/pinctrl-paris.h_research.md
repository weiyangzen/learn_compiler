# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.h

Source group: `group-003010-a1f28c6d539e`
Grouped report: `Docs/researches/groups/group-003010-a1f28c6d539e_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-paris.h`
- Purpose: shared Paris-driver declarations and helper macros for defining SoC pin/function/EINT metadata.
- Important symbols: `MTK_EINT_FUNCTION`, `MTK_FUNCTION`, `MTK_PIN`, `MTK_EINT_PIN`, `PINCTRL_PIN_GROUP`, `mtk_paris_pinctrl_probe()`, `mtk_paris_pinctrl_pm_ops`, `mtk_pctrl_show_one_pin()`.
- Dependencies: common pinctrl headers plus MediaTek-specific `mtk-eint.h` and `pinctrl-mtk-common-v2.h`.
- Integration role: every Paris-style SoC pin header uses these macros to produce arrays of `struct mtk_pin_desc` and, where needed, `struct mtk_eint_pin`.
- Risks: the macros hide compound-literal array creation for `.funcs`, which is convenient but opaque when debugging initializer issues. `MTK_PIN` also trusts callers to provide a valid drive-group token and a properly terminated function list via the macro wrapper.
- Study notes: `PINCTRL_PIN_GROUP` packages a pingroup and function-data pair, but the common Paris driver shown here mostly operates in a one-pin-per-group model; this macro is likely for SoC descriptions in adjacent code not shown.
