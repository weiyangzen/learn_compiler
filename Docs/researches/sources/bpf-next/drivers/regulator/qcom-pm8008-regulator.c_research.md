# Research: sources/bpf-next/drivers/regulator/qcom-pm8008-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/qcom-pm8008-regulator.c`
- Purpose: platform driver registering seven PM8008 LDOs off a parent “secondary” regmap.
- Important symbols: `pm8008_reg_data[]` is the rail catalog; `pm8008_regulator_set_voltage_sel()` and `_get_voltage_sel()` use little-endian 16-bit millivolt values instead of a simple selector bitfield; ramp delay comes from `LDO_STEPPER_CTL_REG`.
- Dependencies/integration: requires parent platform/MFD device exporting a regmap named `"secondary"`, Linux regulator core, and platform device ID `pm8008-regulator`.
- Configuration behavior: LDO1/2 use NLDO ranges, LDO3-7 use PLDO ranges; each descriptor gets supply name, dropout voltage, enable register, and runtime-derived ramp delay.
- Risks: probe registers regulators without visible DT child parsing in this file, so its integration depends heavily on unseen parent/MFD setup. Descriptor `list_voltage` uses the linear helper while voltage programming uses custom bulk read/write millivolt encoding.
- Study notes: the custom 16-bit voltage programming is the main thing to remember; this driver is not selector-register shaped like most regulator drivers.
