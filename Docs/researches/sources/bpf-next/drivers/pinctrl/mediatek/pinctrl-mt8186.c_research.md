# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8186.c

Source group: `group-003004-55d4c5962e8f`
Grouped report: `Docs/researches/groups/group-003004-55d4c5962e8f_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8186.c`
- Purpose: Paris-style MT8186 pinctrl description with richer pull-mode modeling, raw advanced-drive support, and explicit resistor-selection metadata.
- Important symbols/config: the bulk of the file is `mt8186_pin_*_range[]` tables for standard fields plus `PU`, `PD`, `PUPD`, `R0`, `R1`, `DRV_ADV`, and `RSEL`. `mt8186_pin_rsel_val_range[]` maps encoded RSEL values to effective pull resistor combinations for pins `127`-`146`. `mt8186_pull_type[]` classifies each pin as `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`. `mt8186_data` advertises `nfuncs = 8` and installs raw advanced-drive callbacks.
- Dependencies/integration: uses `pinctrl-paris.h`, MT8186 pin definitions from `pinctrl-mtk-mt8186.h`, 7 register bases named in `mt8186_pinctrl_register_base_names[]`, and Paris PM ops. OF binding is `"mediatek,mt8186-pinctrl"`.
- Risks: this file has three overlapping pull-control models in play, and correctness depends on `pull_type[]` matching the presence of corresponding register ranges. Misclassification of a pin’s pull type would route bias operations through the wrong register family. The advanced-drive and RSEL ranges only cover selected pins, so partial support is intentional and must be preserved carefully.
- Study notes: for MT8186, understanding `pull_type[]` is as important as the raw field maps. The data model is “field tables + per-pin policy table + value translation table”.
