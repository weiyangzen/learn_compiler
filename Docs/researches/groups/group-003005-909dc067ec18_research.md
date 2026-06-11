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

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8192.c`

This is the MT8192 pinctrl description file. Like MT8189, it is table-driven SoC metadata consumed by the generic Paris driver, but it targets a larger pin space (`0..228`) and a different register-bank topology (`iocfg0`, `iocfg_rm`, `iocfg_bm`, `iocfg_bl`, `iocfg_br`, `iocfg_lm`, `iocfg_lb`, `iocfg_rt`, `iocfg_lt`, `iocfg_tl`).

Important symbols/configuration:
- The opening comment documents the physical MMIO bank split; `i_base` values in the field tables refer to those base-name slots.
- `mt8192_pin_*_range[]` cover mode/dir/di/do plus `SMT`, `IES`, `PU`, `PD`, `DRV`, `PUPD`, `R0`, `R1`, `DRV_ADV`, and `RSEL`.
- `mt8192_pull_type[]` mixes three pull models across the pin set:
  - plain `PU/PD`,
  - `PUPD + R1/R0`,
  - `PU/PD + RSEL` on selected pins such as `118..125`, `139..142`, `160..161`, `200..205`.
- `mt8192_reg_cals[]` wires each register class to its range array.
- `mt8192_data` provides the pin list, base names, EINT config, pull-type map, and generic bias/drive callbacks. Unlike MT8189/MT8195, no `pin_rsel` value table is visible in this file.

Dependencies and integration role:
- Includes `<linux/module.h>`, `pinctrl-mtk-mt8192.h`, and `pinctrl-paris.h`.
- Uses the generic callbacks `mtk_pinconf_bias_set_combo`, `mtk_pinconf_bias_get_combo`, `mtk_pinconf_drive_set_rev1/get_rev1`, and `mtk_pinconf_adv_drive_set_raw/get_raw`.
- EINT hardware is described by `mt8192_eint_hw` with `ports = 7`, `ap_num = 224`, `port_mask = 7`.
- Registered for Device Tree compatible `"mediatek,mt8192-pinctrl"` and probed by `mtk_paris_pinctrl_probe`.

Risks and study notes:
- The big maintenance hazard is cross-bank mapping: MT8192 spreads pins over many IO banks, so bank-index errors are easy to make and hard to spot.
- `DRV_ADV` is only present for subsets of pins, and one entry (`89`, `90`) uses 5-bit width while most advanced-drive entries use 3 bits; that asymmetry matters if debugging signal-strength configuration.
- Because no `pin_rsel` resistance-value lookup table is present here, visible support is stronger for raw register mapping than for symbolic resistor decoding; verify how the core handles RSEL-type pins on this SoC before assuming user-visible ohmic values.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8195.c`

This is the MT8195 SoC pinctrl data file. It follows the same Paris-driver pattern but for a smaller pin count (`0..144`) and seven IO configuration banks (`iocfg0`, `iocfg_bm`, `iocfg_bl`, `iocfg_br`, `iocfg_lm`, `iocfg_rb`, `iocfg_tl`).

Important symbols/configuration:
- `mt8195_pin_*_range[]` define register mappings for mode/dir/di/do, input enable (`IES`), Schmitt trigger (`SMT`), pull-up/down, `PUPD`, `R0`, `R1`, normal drive, advanced drive, and `RSEL`.
- `PINS_FIELD_BASE` is used heavily here to compress contiguous ranges that share register layout, especially in `smt` and `drv` tables.
- `mt8195_pull_type[]` shows a dense mix of pull models:
  - pins `0..5`, `77..96`, `104..107`, `110..127` use `PUPD_R1R0`,
  - several pins such as `8..17`, `29..30`, `34..35`, `44..45` use `PU_PD_RSEL`,
  - many others use simple `PU_PD`.
- `mt8195_pin_rsel_val_range[]` maps RSEL codes to actual pull resistances for four pin groups: `8..17`, `29..30`, `34..35`, `44..45`.
- `mt8195_reg_cals[]` and `mt8195_data` connect the tables to the generic driver and callbacks.

Dependencies and integration role:
- Depends on `pinctrl-mtk-mt8195.h` and `pinctrl-paris.h`.
- Uses the generic Paris probe path and common bias/drive helpers; registration is built-in via `arch_initcall`.
- `mt8195_eint_hw` defines EINT capabilities with `ports = 7`, `ap_num = 225`, `port_mask = 0xf`.
- Device Tree match is `"mediatek,mt8195-pinctrl"`.

Risks and study notes:
- MT8195 mixes three pull-control schemes within a relatively small pin space, so debugging bias issues requires checking `pull_type[]` first, not just the pin number’s `PU/PD` table entry.
- `RSEL` support is narrowly scoped but fully value-mapped; this file is a good reference for how MediaTek pairs raw `RSEL` fields with semantic resistor tables.
- The aggressive use of grouped macros (`PINS_FIELD_BASE`) reduces duplication but raises the risk that a bad shared definition affects multiple adjacent pins at once.
