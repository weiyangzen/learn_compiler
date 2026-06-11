# Research: sources/bpf-next/drivers/power/supply/ds2780_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/ds2780_battery.c`
- 1-wire/platform battery driver layered over shared `w1_ds2780` bus helpers, exposing runtime battery metrics and a large sysfs surface for PMOD, sense resistor, RSGAIN, PIO, and binary EEPROM access.
- Important symbols are the raw decode helpers for voltage/temp/current/ACR/RAAC, `ds2780_set_sense_register()` / `ds2780_set_rsgain_register()`, and the two binary EEPROM attributes (`param_eeprom`, `user_eeprom`) that write through and then persist via copy+recall.
- It integrates as a platform driver whose parent is the W1 device, with extra sysfs groups attached through `power_supply_config`; risks are simplistic status inference that ignores supply context, no background refresh or interrupt-driven updates, and user-writable calibration/EEPROM knobs that can permanently change hardware behavior with minimal validation.
