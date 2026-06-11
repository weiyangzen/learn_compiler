# Research: sources/bpf-next/drivers/hwmon/chipcap2.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/chipcap2.c`
- Purpose: I2C hwmon driver for Amphenol ChipCap 2 humidity/temperature sensors, including writable humidity alarm thresholds and optional IRQ-driven ready/alarm handling.
- Important symbols/config: command-mode protocol (`CC2_START_CM`, EEPROM alarm registers), power control via exclusive regulator `vdd`, conversion helpers `cc2_rh_convert()/cc2_temp_convert()`, and measurement flow split across `cc2_enable()`, `cc2_read_measurement()`, and command-mode helpers for EEPROM access.
- Integration/risk/study notes: depends on plain I2C, regulator control, optional named IRQs `ready/low/high`, and hwmon humidity attributes. Risks are tight timing windows around command mode entry, many power-cycle/error paths, and alarm-status logic relying on a fresh measurement plus sticky software flags.
