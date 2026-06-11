# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.h

Source group: `group-003006-50b91773e2a9`
Grouped report: `Docs/researches/groups/group-003006-50b91773e2a9_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-common-v2.h`
Purpose: Public interface and data-model header for the newer MediaTek pinctrl framework. It defines register-field macros, pin/range descriptors, pull-type flags, and the main `mtk_pin_soc` / `mtk_pinctrl` structures consumed by `pinctrl-mtk-common-v2.c` and SoC drivers.

Important symbols/configuration: `PIN_FIELD_CALC`, `PIN_FIELD`, `PINS_FIELD`, and `PIN_RSEL` are the table-construction macros used heavily by SoC files. `enum { PINCTRL_PIN_REG_* }` is the canonical field namespace shared across SoC tables and common helpers. `MTK_PULL_*` flags define the selectable bias models and combinations. `struct mtk_pin_field_calc` describes how pins map to register fields; `struct mtk_pin_rsel` adds resistance-selection metadata. `struct mtk_pin_soc` is the major integration contract, holding tables, EINT data, base-name metadata, pull typing, and function pointers for bias/drive operations.

Dependencies: Includes GPIO and EINT definitions and refers to kernel pinctrl core types like `group_desc` and `pinfunction`, which are not defined here. It is tightly coupled to the common-v2 implementation.

Integration role: Every common-v2 SoC driver populates `mtk_pin_soc` using the types/macros declared here; the common-v2 C file exports the runtime against this ABI-like contract.

Risks: The header carries a large amount of implicit protocol. For example, `pull_type[]` indices must align exactly with pin numbers, field arrays must be sortable, and `nbase_names` must match DT `reg-names` ordering assumptions in `mtk_build_eint()`. Misuse is not strongly type-checked.

Study notes: Treat this as the schema for newer MediaTek pinctrl drivers. Understanding `mtk_pin_field_calc`, `mtk_pin_reg_calc`, and `mtk_pin_soc` is more valuable than memorizing individual helper prototypes.
