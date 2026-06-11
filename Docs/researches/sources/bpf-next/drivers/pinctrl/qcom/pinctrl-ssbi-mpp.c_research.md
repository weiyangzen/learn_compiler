# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-mpp.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-mpp.c`
Purpose: Qualcomm PM8xxx SSBI MPP driver for legacy multipurpose pins. It maps each pin into digital, analog, or sink modes and reuses the gpiochip interface for simple input/output access.

Important symbols/configuration:
- `struct pm8xxx_pin_data` stores the logical mode plus mode-specific knobs: paired, DTEST, AMUX, analog output level, sink drive strength, pullup.
- `pm8xxx_mpp_update()` is the core encoder: it translates software state into the single SSBI MPP register’s `type`, `level`, and `ctrl` fields.
- `pm8xxx_pin_populate()` is the reverse decoder used during probe.
- Custom pinconf params are `qcom,amux-route`, `qcom,dtest`, `qcom,analog-level`, and `qcom,paired`.
- `pm8821_mpp_child_to_parent_hwirq()` special-cases IRQ offset `+24`; others use `+0x80`.

Dependencies/integration:
- Depends on regmap-backed parent PMIC access, pinctrl/gpiolib, DT matching, and hierarchical IRQ plumbing.
- Unlike the SPMI MPP driver, most hardware state is compressed into one register per pin, so mode transitions are encoded in `pm8xxx_mpp_update()` rather than spread across several registers.

Risks:
- `pm8xxx_mpp_direction_output()` ignores its `value` argument and only reapplies cached `output_value`.
- `pm8xxx_mpp_direction_input()` sets `input = true` for digital mode without clearing `output`, so prior output state can leave the pin bidirectional.
- In analog mode, `pm8xxx_mpp_direction_input()` sets both `input` and `output`, but `pm8xxx_mpp_update()` treats any analog pin with `output` set as analog output; that looks internally inconsistent.
- `pm8xxx_pin_populate()` decodes `PM8XXX_MPP_TYPE_DTEST_OUTPUT` with `pin->dtest = ctrl` for `ctrl >= 1`, while encode uses `ctrl = dtest - 1`; first DTEST value is not round-tripped.

Study notes:
- This file is compact but stateful: config setters mostly mutate cached booleans/fields and rely on one later re-encode step.
- Debug output is mode-specific and a good guide to intended semantics.
