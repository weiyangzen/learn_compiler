# Research: sources/bpf-next/drivers/leds/leds-lp8860.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-lp8860.c`
- Purpose: I2C LED driver for TI LP8860 display-cluster/backlight-style hardware, using regmap.
- Important symbols/config: dense register map including EEPROM area, module parameter `program_eeprom`, `lp8860_eeprom_disp_regs` static programming table, `lp8860_regmap_config`.
- Core behavior: `lp8860_brightness_set()` scales LED brightness to a 16-bit display brightness value written across `DISP_CL1_BRT_MSB/LSB`; `lp8860_fault_check()` reads and clears FAULT/LED_FAULT; optional `lp8860_program_eeprom()` unlocks and bulk-programs EEPROM.
- Integration role: standalone `i2c_driver`; probe sets up optional enable GPIO, optional `vled` regulator, a single child LED node via `devm_led_classdev_register_ext`.
- Dependencies: regmap, regulator, GPIO, OF child LED definition.
- Risks/study notes: EEPROM programming is user-controlled via module param and can consume limited reprogram cycles; driver only uses the first available child node; it does not expose per-channel CL2/CL3/CL4 controls despite register definitions.
