# Research: sources/bpf-next/drivers/power/supply/intel_dc_ti_battery.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/intel_dc_ti_battery.c`
- Purpose: battery driver for the Intel Dollar Cove TI PMIC coulomb counter, paired with `adc-battery-helper` for voltage-based capacity estimation.
- Important symbols/config: `dc_ti_battery_get_voltage_and_current_now()` enables the PMIC coulomb counter, reads VBAT via IIO, then reads latched accumulator/sample-counter registers and applies EEPROM-derived `cc_gain` / `cc_offset` calibration; `dc_ti_battery_hw_init()` calibrates the PMIC and reads trim values from EEPROM banks.
- Dependencies/integration: uses parent `intel_soc_pmic->regmap`, one IIO `"VBAT"` channel, optional `"charged"` GPIO, ACPI quirk gating, a required `"monitored-battery"` firmware reference, and the shared `adc-battery-helper` property/mode logic; runtime PM ops are delegated to the helper.
- Risks/study notes: current calculation divides by `smpl_ctr` without a visible zero guard; EEPROM relock errors are ignored; the driver is intentionally suspended-state blind and relies on helper logic for capacity rather than integrating coulomb counts across suspend/off time.
