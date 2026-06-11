# Research: sources/bpf-next/drivers/power/supply/ds2781_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/ds2781_battery.c`
- DS2781 variant of the DS2780 design: same platform-over-W1 structure, same style of sysfs hardware-tuning interfaces, but using the DS2781 register map and its own bus helpers.
- Key code paths are the raw read/write helpers, voltage/temp/current decoding, `ds2781_get_status()` which combines `power_supply_am_i_supplied()` with current/capacity thresholds, and the EEPROM-backed setters for PMOD, sense resistor, and RSGAIN.
- Integration role matches DS2780 closely, including binary EEPROM exposure through the power-supply sysfs group; risks are similar as well: status heuristics are coarse, there is no event/poll refresh layer beyond immediate bus reads, and calibration/EEPROM writes are persistent and only lightly range-checked.
