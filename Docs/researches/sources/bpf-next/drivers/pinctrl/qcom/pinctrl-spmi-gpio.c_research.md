# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-gpio.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-gpio.c`
Purpose: Qualcomm SPMI PMIC GPIO pinctrl+gpio+IRQ driver. It discovers per-pin capabilities from PMIC subtype registers, exposes pins as single-pin pinctrl groups, supports Qualcomm-specific pinconf options, and wires child GPIO IRQs into the parent SPMI interrupt domain.

Important symbols/configuration:
- `struct pmic_gpio_pad` is the software shadow for each pin: enable state, direction, output level, pull, drive, mux function, analog/DTEST selections.
- `pmic_gpio_bindings[]` adds DT pinconf keys like `qcom,pull-up-strength`, `qcom,drive-strength`, `qcom,atest`, `qcom,analog-pass`, `qcom,dtest-buffer`.
- `pmic_gpio_set_mux()` and `pmic_gpio_config_set()` are the main hardware programming paths; both rewrite PMIC mode/output/pull/VIN/DTEST/enable registers.
- `pmic_gpio_populate()` reads PMIC type/subtype/register state at probe time and derives capabilities such as `lv_mv_type`, `have_buffer`, `num_sources`.
- `pmic_gpio_of_match[]` is effectively the supported PMIC inventory and pin-count database.

Dependencies/integration:
- Uses Linux pinctrl, pinmux, pinconf, gpiolib, gpio-irqchip, regmap, OF IRQ, and SPMI parent device data.
- IRQ integration is hierarchical: child GPIO hwirq is offset by `pid_base`, parent fwspec is four-cell with `usid`, `parent_hwirq`, reserved zero, and trigger type.
- Device tree compatibility drives `npins`; `"reg"` provides the PMIC peripheral base.

Risks:
- `pmic_gpio_populate()` unconditionally sets `pad->is_enabled = true` instead of decoding `PMIC_GPIO_REG_EN_CTL`; the software cache can diverge from hardware-disabled pins.
- `pmic_gpio_direction_output()` only sets `PIN_CONFIG_LEVEL`; if input was previously enabled the pin can remain bidirectional because `input_enabled` is not cleared.
- `pmic_gpio_config_set()` only ever sets `analog_pass = true`; there is no visible path to clear it through a later config update.
- Error text in `pmic_gpio_set_mux()` says `"LV/MV subtype doesn't have func3/func4"` inside the `!pad->lv_mv_type` branch, which reads backward and can mislead debugging.

Study notes:
- Non-LV/MV and LV/MV subtypes use different register encodings for mux and DTEST, so the function index remapping in `pmic_gpio_set_mux()` and debug-show logic matters.
- The driver treats every pin as both a pinctrl group and a gpiochip line, with optional legacy `gpiochip_add_pin_range()` fallback when `gpio-ranges` is absent.
