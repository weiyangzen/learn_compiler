# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8167.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8167.c`
- Purpose: legacy MT8167 pinctrl description using common MediaTek helpers plus explicit special-case IES/SMT/PUPD tables.
- Important symbols/config: `mt8167_drv_grp` defines 3 drive classes; `mt8167_pin_drv` maps pin ranges to drive registers around `0xd00`..`0xd70`; `mt8167_spec_pupd` covers pins that use combined `pupd/r1/r0` programming; `mt8167_ies_set` and `mt8167_smt_set` split input-enable and Schmitt-trigger ranges. `mt8167_pinctrl_data` sets `.pullen_offset = 0x0500`, `.pullsel_offset = 0x0600`, `.pinmux_offset = 0x0300`, `type1_start = type1_end = 125`, and EINT debounce capacity `db_cnt = 64`.
- Dependencies/integration: built on `pinctrl-mtk-common.h`, MT8167 pin definitions from `pinctrl-mtk-mt8167.h`, common probe `mtk_pctrl_common_probe`, and suspend support via `pm_sleep_ptr(&mtk_eint_pm_ops)`. OF binding is `"mediatek,mt8167-pinctrl"` and `MODULE_DEVICE_TABLE(of, ...)` is emitted.
- Risks: tables are long and partially sparse, with special handling concentrated in a few scattered pin ranges; maintaining consistency between `pin_drv`, `spec_pupd`, `spec_ies`, and `spec_smt` is the main review hazard. `ap_num = 169` is noticeably larger than the highest drive-mapped pins shown here, so pin numbering is coming from external pin tables and must stay aligned.
- Study notes: compared with older legacy files, this one adds PM integration and a larger debounce table but still keeps SoC behavior entirely in static data plus common helper callbacks.
