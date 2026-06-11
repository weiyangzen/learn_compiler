# Research: sources/bpf-next/include/linux/mfd/gsc.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/gsc.h`
Purpose: common definitions for the Gateworks System Controller (GSC), including I2C device addresses, core register offsets/bit positions, regmap callbacks, and parent-device state. Important symbols: device addresses (`GSC_MISC`, `GSC_HWMON`, EEPROM banks, RTC), common registers (`GSC_CTRL_0/1`, IRQ, firmware version/CRC), control/IRQ bit positions, `gsc_read()/gsc_write()` callbacks, and `struct gsc_dev` holding primary/hwmon I2C clients, regmap, and firmware metadata. Dependencies/integration: uses regmap and I2C; this header supports an MFD parent that exposes watchdog/interrupt/hwmon-like children. Risks/study notes: bit definitions are positions, not masks, so callers typically need `BIT()` themselves. The enum for register offsets is anonymous and compact, which is fine in C but less grep-friendly than prefixed macros.
