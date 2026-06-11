# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8135.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8135.c`
- Purpose: legacy MT8135 pinctrl driver with a custom special-pull implementation instead of using the common `samereg` helper.
- Important symbols/config: local `struct mtk_spec_pull_set` and `SPEC_PULL` entries encode per-pin `pupd`, `r0`, and `r1` locations; `spec_pull_set()` searches `spec_pupd[]` and programs pull direction plus resistor state according to `MTK_PUPD_SET_R1R0_*`. `mt8135_drv_grp` has 4 drive classes, including a wider `4..32` mA class. `mt8135_pinctrl_data` uses legacy fixed offsets, `type1_start = 34`, `type1_end = 149`, and EINT `ap_num = 192`.
- Dependencies/integration: uses `pinctrl-mtk-common.h`, SoC pin tables from `pinctrl-mtk-mt8135.h`, `regmap`, and the shared `mtk_pctrl_common_probe`. DT match is `"mediatek,mt8135-pinctrl"`.
- Risks: `spec_pull_set()` does a linear search through `spec_pupd[]` on each call and is tightly coupled to exact register semantics. It writes raw `pupd_bit` / `r0_bit` / `r1_bit` values via `regmap_write`, which is easy to misread during review because correctness depends on the hardware’s set/reset register convention. Any bad table entry directly misprograms pull resistors.
- Study notes: this file is the clearest example in the set of SoC-specific logic escaping the generic framework. If studying behavior, focus on `spec_pull_set()` first, then map how its callback is installed through `.spec_pull_set`.
