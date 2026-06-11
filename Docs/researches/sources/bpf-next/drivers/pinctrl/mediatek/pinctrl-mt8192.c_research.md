# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt8192.c

Source group: `group-003005-909dc067ec18`
Grouped report: `Docs/researches/groups/group-003005-909dc067ec18_research.md`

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
