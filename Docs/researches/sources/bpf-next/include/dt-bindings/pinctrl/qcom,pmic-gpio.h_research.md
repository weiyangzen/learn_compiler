# Research: sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-gpio.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-gpio.h`
Purpose: Qualcomm PMIC GPIO binding constants covering pull-up type, drive strength, per-PMIC power-source selections, and string-valued function names. Important symbols: `PMIC_GPIO_PULL_*`, `PMIC_GPIO_STRENGTH_*`, multiple `PMxxxx_GPIO_*` supply selectors, `PMIC_GPIO_FUNC_*`, and model-specific aliases like `PM8038_GPIO1_2_LPG_DRV`. Dependencies: none. Integration: DTS for Qualcomm PMIC GPIO controllers uses these numeric/string literals in binding properties. Risks/study: model-specific supply enums are not interchangeable, notes document pins with reduced option sets, and function aliases intentionally collapse to common strings.
