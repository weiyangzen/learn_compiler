# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8189.c

Source group: `group-003005-909dc067ec18`
Grouped report: `Docs/researches/groups/group-003005-909dc067ec18_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8189.c`

This is the MT8189 SoC-specific data file for the generic MediaTek Paris pinctrl driver. It is almost entirely declarative: large `mt8189_pin_*_range[]` tables describe how pin numbers map onto register bases, offsets, bit positions, and field widths for mode, direction, input/output state, Schmitt trigger, input enable, TDSEL/RDSEL, pull control, drive strength, advanced drive, and resistor selection.

Important symbols/configuration:
- `PIN_FIELD_BASE` and `PINS_FIELD_BASE` wrap `PIN_FIELD_CALC(...)` and encode per-pin or contiguous-pin register layout.
- `mt8189_pull_type[]` classifies every pin 0..182 into `MTK_PULL_PU_PD_TYPE`, `MTK_PULL_PUPD_R1R0_TYPE`, or `MTK_PULL_PU_PD_RSEL_TYPE`; this decides which generic bias logic the core uses.
- `mt8189_pin_rsel_val_range[]` provides the logical pull-resistor values for RSEL-capable pins, notably pins `51..68` and `180..181`.
- `mt8189_reg_cals[]` is the central dispatch table from `PINCTRL_PIN_REG_*` enum to the corresponding range array.
- `mt8189_data` binds everything together for the core: pin list (`mtk_pins_mt8189`), EINT mapping (`eint_pins_mt8189`), base names, pull/drive callbacks, and raw/advanced drive helpers.
- Device Tree integration is via `"mediatek,mt8189-pinctrl"` and `mtk_paris_pinctrl_probe`; registration is built-in via `arch_initcall`.

Dependencies and integration role:
- Depends on `pinctrl-mtk-mt8189.h` for pin descriptors/EINT pin data and on `pinctrl-paris.h` for the generic MediaTek pinctrl framework, register helpers, and common pinconf callbacks.
- `mt8189_eint_hw` configures the external interrupt controller view: `ports = 3`, `ap_num = 210`, debounce support via `debounce_time_mt6765`.
- The file contributes no runtime logic beyond driver registration; correctness lives in the tables.

Risks and study notes:
- Main risk is table accuracy: a single wrong base index, offset, or bit width silently misconfigures hardware.
- MT8189 exposes more bias tuning than older/simple SoCs: it has both `TDSEL`/`RDSEL` and explicit `RSEL` value tables, so pin behavior depends on matching `pull_type[]` with the right register families.
- Repeated fields in `tdsel`/`rdsel` tables suggest shared analog settings across pin groups; that is worth comparing against datasheet bank layout when debugging bias anomalies.
