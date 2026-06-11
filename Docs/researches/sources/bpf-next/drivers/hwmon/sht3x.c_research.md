# Research: sources/bpf-next/drivers/hwmon/sht3x.c

Source group: `group-001896-f0098f779770`
Grouped report: `Docs/researches/groups/group-001896-f0098f779770_research.md`

## `sources/bpf-next/drivers/hwmon/sht3x.c`
- Purpose: I2C hwmon driver for Sensirion SHT3x/STS3x sensors with periodic/single-shot modes, programmable alert limits, heater control, and debugfs serial number.
- Important symbols: periodic command tables by repeatability and frequency, `limit_commands[]` for min/max and hysteresis registers, `sht3x_select_command()` choosing between periodic and single-shot operation, and `limits_update()/limit_write()` for packed temp+humidity alert thresholds.
- Dependencies/config: full I2C (not SMBus), hwmon with writable chip update interval and limit attributes, debugfs, CRC8 table support.
- Integration role: probe clears status, initializes repeatability and mode, reads limit registers after a short delay, registers the hwmon device with extra attributes, and publishes the serial number in debugfs.
- Risks/study notes: response CRC bytes are read but not validated in normal measurement/limit/status paths; switching update interval out of periodic mode requires an explicit break command; STS3x disables humidity visibility entirely via `chip_id` checks.
