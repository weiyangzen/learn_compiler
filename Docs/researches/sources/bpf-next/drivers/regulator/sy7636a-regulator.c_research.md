# Research: sources/bpf-next/drivers/regulator/sy7636a-regulator.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/sy7636a-regulator.c`
- Purpose: regulator child driver for SY7636A, exposing a `vcom` rail and coordinating required GPIOs/regulators around an EPD power chip.
- Key symbols/config: `sy7636a_data` stores parent regmap plus `pgood`, `enable`, and `vcom-en` GPIOs; `sy7636a_get_vcom_voltage_op()` reconstructs a multi-register VCOM setting from low/high adjust registers; status is reported from the `pgood_gpio` rather than a PMIC status register.
- Dependencies/integration/risk notes: platform child depends on parent MFD regmap, optional upstream `vin` regulator via `devm_regulator_get_enable_optional()`, and GPIO descriptors; probe also zeroes `SY7636A_REG_POWER_ON_DELAY_TIME`; risks include sparse regulator ops (no set_voltage path), dependence on parent/GPIO sequencing, and status semantics that reflect external power-good wiring instead of direct regulator state.
