# Research: sources/bpf-next/drivers/rtc/rtc-rv3032.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rv3032.c`
RV3032 is the RV3028-style design expanded with more EEPROM/NVRAM space, backup-switch parameters, trickle charger policy, optional clock-output provider, and hwmon temperature reporting. The important paths are `rv3032_enter_eerd()`/`rv3032_update_cfg()` for EEPROM-backed config, `rv3032_trickle_charger_setup()` for DT-driven PMU configuration, `rv3032_read_offset()`/`set_offset()` for coarse ppm trim, and the clkout code that supports fixed xtal-derived rates or high-frequency divider output. Integration depends on regmap, nvmem, optional IRQs, `COMMON_CLK`, and `HWMON`; visible behavioral constraints are minute-resolution alarms, mutual exclusion between backup-switch configuration and an explicitly configured trickle charger, and a hardcoded EEPROM user window starting at `RV3032_EEPROM_USER`.
