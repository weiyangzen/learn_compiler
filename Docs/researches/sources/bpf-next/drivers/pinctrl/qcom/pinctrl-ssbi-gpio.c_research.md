# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-gpio.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-gpio.c`
Purpose: Qualcomm PM8xxx SSBI GPIO driver using legacy banked register programming. It exposes GPIOs as pinctrl groups with Qualcomm-specific pull/drive controls and hierarchical IRQ support.

Important symbols/configuration:
- `struct pm8xxx_pin_data` shadows the banked register state: power source, input/output mode, open-drain, bias, drive strength, disable, mux function, inversion.
- `pm8xxx_read_bank()` / `pm8xxx_write_bank()` implement the bank-select protocol; every logical pin spans banks 0..5.
- `pm8xxx_pin_config_set()` batches changed banks via a local bitmask and writes only affected banks.
- `pm8xxx_pin_populate()` reconstructs pin state from banked hardware registers at probe time.
- Custom pinconf params are `qcom,drive-strength` and `qcom,pull-up-strength`.

Dependencies/integration:
- Uses regmap from the parent SSBI PMIC, Linux pinctrl/gpiolib/of-irq APIs, and parent IRQ domain wiring with a fixed `+0xc0` parent offset.
- Compatibility data supplies pin count; register addresses are fixed from `SSBI_REG_ADDR_GPIO_BASE`.

Risks:
- Several write paths ignore hardware write failures: `pm8xxx_pinmux_set_mux()`, `pm8xxx_gpio_direction_input()`, and `pm8xxx_gpio_direction_output()` always return success.
- `pm8xxx_pin_config_set()` also ignores return values from `pm8xxx_write_bank()`, so configuration errors may be silent.
- State is partially sticky: config operations flip fields on and off, but mux/inversion updates are not driven through the same bank-mask path.
- GPIO input reads depend on `chip->to_irq()` plus `irq_get_irqchip_state()`; if IRQ mapping is unavailable, `.get()` cannot read live input state.

Study notes:
- The implementation is bank-centric rather than register-field-centric; understanding banks 0..5 is key to tracing behavior.
- Physical GPIO numbering is 1-based in DT/IRQ translation and 0-based internally.
