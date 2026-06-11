# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6765.c

Source group: `group-003002-e202e13aaa07`
Grouped report: `Docs/researches/groups/group-003002-e202e13aaa07_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6765.c`
Purpose: data-only MediaTek MT6765 pinctrl driver binding SoC-specific pin register layouts into the generic `pinctrl-paris` backend.

Important symbols/configuration: `PIN_FIELD_BASE`/`PINS_FIELD_BASE` encode per-pin/per-range register mappings across 8 IO config bases; `mt6765_*_range[]` tables define mode, direction, input/output, Schmitt trigger, pull up/down, TDSEL/RDSEL, drive strength, advanced pull (`PUPD`, `R0`, `R1`), and input enable. `mt6765_reg_cals` indexes those tables by `PINCTRL_PIN_REG_*`. `mt6765_eint_hw` sets EINT limits (`ap_num = 160`, `db_cnt = 13`, `db_time = debounce_time_mt6765`). `mt6765_data` wires in combo bias helpers, raw drive helpers, and advanced pull helpers.

Dependencies: `pinctrl-mtk-mt6765.h` supplies `mtk_pins_mt6765` and debounce data; `pinctrl-paris.h` supplies the generic MediaTek pinctrl core, register calc macros, and probe/helper callbacks.

Integration role: matched by `compatible = "mediatek,mt6765-pinctrl"` and registered through `mtk_paris_pinctrl_probe`; this file is the SoC descriptor layer between DT and the common driver.

Risks: almost all behavior is table-driven, so bad offsets/bit positions would misconfigure pins with no local guardrails. Many feature tables only cover subsets of pins even though mode/dir cover `0..202`, so unsupported-feature assumptions must be checked against the header/common code.

Study notes: read this alongside `pinctrl-mtk-mt6765.h` for pin numbering/groups and `pinctrl-paris.h` for how `PINCTRL_PIN_REG_*` tables are consumed.
