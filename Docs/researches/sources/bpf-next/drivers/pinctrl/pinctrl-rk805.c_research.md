# Research: sources/bpf-next/drivers/pinctrl/pinctrl-rk805.c

Source group: `group-003022-98773c946d3c`
Grouped report: `Docs/researches/groups/group-003022-98773c946d3c_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-rk805.c`
- Purpose: compact pinctrl + GPIO driver for Rockchip PMIC pins on `RK805`, `RK806`, and `RK816`. It exposes PMIC pins both through gpiolib and the generic pinctrl/pinconf interfaces.
- Important symbols:
  - `struct rk805_pctrl_info`: per-device state; binds parent `struct rk808`, pin tables, gpio chip, and pinctrl descriptors.
  - `struct rk805_pin_config`: per-pin register layout (`reg`, `fun_reg`, `fun_msk`, `dir_msk`, `val_msk`), which is the core hardware description.
  - Variant-specific tables: `rk805_*_pins_desc`, `rk80[5|6|16]_pin_functions`, `rk80[5|6|16]_pin_groups`, `rk80[5|6|16]_gpio_cfgs`.
  - GPIO path: `rk805_gpio_get/set/get_direction/direction_output`.
  - Pinmux path: `_rk805_pinctrl_set_mux`, `rk805_pinctrl_gpio_request_enable`, `rk805_pmx_gpio_set_direction`.
  - Pinconf path: `rk805_pinconf_get/set` supports only `PIN_CONFIG_LEVEL` and `PIN_CONFIG_INPUT_ENABLE`.
- Dependencies/integration:
  - Depends on parent RK8xx MFD device via `dev_get_drvdata(pdev->dev.parent)` and `rk808->regmap`.
  - Uses Linux pinctrl core, pinconf generic DT mapping, and gpiochip APIs.
  - `device_set_node(&pdev->dev, dev_fwnode(pdev->dev.parent))` makes the PMIC pinctrl child inherit firmware node data from the parent.
- Integration role:
  - Bridges very small PMIC pin sets into the standard kernel pinctrl model.
  - `rk805_pinctrl_probe` selects all per-variant descriptors, then registers GPIO, pinctrl, and a 1:1 GPIO-to-pin range.
- Risks / caveats visible here:
  - `_rk805_pinctrl_set_mux()` logs regmap failures but still returns `0`; mux programming errors are swallowed.
  - `rk805_pinconf_set()` ignores return values from `rk805_gpio_set()` and `rk805_pmx_gpio_set_direction()`, so pinconf may report success on HW write failure.
  - `rk805_pinctrl_set_mux()` assumes `group` equals pin offset; this works only because every group in this file is exactly one pin.
  - `rk805_pinconf_get()` answers `PIN_CONFIG_INPUT_ENABLE` by reading GPIO value, not direction state.
- Study notes:
  - RK805 is output-only GPIO, so many direction/function masks are intentionally absent.
  - RK806 GPIO mode is represented by mux option `FUN5`, unlike RK805/RK816 where GPIO is a dedicated enum value.
  - This file is a good example of a small table-driven PMIC pinctrl driver layered on top of regmap.
