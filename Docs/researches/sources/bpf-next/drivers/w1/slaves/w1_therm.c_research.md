# Research: sources/bpf-next/drivers/w1/slaves/w1_therm.c

Source group: `group-003511-821960f945a0`
Grouped report: `Docs/researches/groups/group-003511-821960f945a0_research.md`

## `sources/bpf-next/drivers/w1/slaves/w1_therm.c`
Purpose: large multi-family temperature driver for DS18S20/DS1822/DS18B20/DS1825/DS28EA00, exposing text sysfs, optional hwmon, bulk conversion support, EEPROM/alarms/resolution controls, and DS28EA00 chain-order discovery. Important symbols include `struct w1_therm_family_data`, per-family converter table `w1_therm_families[]`, core flows `convert_t()`, `read_scratchpad()`, `copy_scratchpad()`, `trigger_bulk_read()`, and feature flags `W1_THERM_CHECK_RESULT` / `W1_THERM_POLL_COMPLETION`. Dependencies are W1 ROM/scratchpad/power-supply commands, hwmon when reachable, strong-pullup support, and master-level `therm_bulk_read` file created dynamically. Integration role: the most feature-rich slave driver, effectively the reference design for sensor-like W1 families. Risk/study note: it mixes reference counting, mutex retries, unlock-during-sleep, and per-master dynamic sysfs creation; the distinction between `reset_select_slave()` here and the generic `w1_reset_select_slave()` matters because SKIP ROM is unsafe during some discovery/conversion scenarios.
