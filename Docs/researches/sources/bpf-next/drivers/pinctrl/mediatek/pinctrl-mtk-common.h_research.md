# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.h

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common.h`
Purpose: Header for the older MediaTek pinctrl framework. It defines pin/function descriptors, drive-group metadata, special pull/IES/SMT tables, SoC device data, and exported helper interfaces used by older SoC drivers.

Important symbols/configuration: `MTK_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION` build `mtk_desc_pin` tables. `SET_ADDR` / `CLR_ADDR` encode the set/clear register stride logic. `struct mtk_drv_group_desc`, `struct mtk_pin_drv_grp`, `struct mtk_pin_spec_pupd_set_samereg`, and `struct mtk_pin_ies_smt_set` define the old framework’s main metadata tables. `struct mtk_pinctrl_devdata` is the core SoC contract, including offsets, group tables, special callbacks, EINT layout, and pinmux geometry.

Dependencies: Pulls in regmap, generic pinconf, pinctrl core, and `mtk-eint.h`. It is the companion schema to `pinctrl-mtk-common.c`.

Integration role: Older SoC drivers populate `mtk_pinctrl_devdata` and pin descriptor arrays declared against this header, then hand them to `mtk_pctrl_common_probe()`.

Risks: Many semantics are convention-based. Callback contracts such as `spec_pull_set()` returning zero on success/nonzero on fallback are easy to misuse. `NO_EINT_SUPPORT` is an 8-bit `255` here, unlike the v2 header’s `U16_MAX`, so mixing descriptor styles would be incorrect.

Study notes: This header and `pinctrl-mtk-common-v2.h` represent two distinct MediaTek driver generations. The old header is centered on per-SoC callback hooks and coarse register offsets rather than generalized field calculation.
