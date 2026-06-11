# Research: sources/bpf-next/drivers/rtc/rtc-rc5t583.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rc5t583.c`
- Purpose: RTC subdevice driver for the Ricoh `RC5T583` PMIC, supporting time and a year-based alarm delivered through the PMIC interrupt tree.
- Important symbols/config: `NUM_TIME_REGS`, `NUM_YAL_REGS`, `SET_YAL`, and `GET_YAL_STATUS` describe the RTC and year-alarm register blocks; `rc5t583_rtc_ops` exposes read/set time and alarm enable.
- Dependencies: parent `rc5t583` MFD device/regmap, platform IRQ base from platform data, RTC core.
- Integration role: `probe()` clears pending RTC IRQ bits, zeroes the adjust register, derives the RTC IRQ from `irq_base + RC5T583_IRQ_YALE`, requests a threaded IRQ, and registers the RTC device.
- Risks: if `irq_base <= 0`, probe warns and returns `ret` without registering the RTC device, which means the driver can appear to probe successfully while providing no RTC instance. The interrupt routing depends on legacy platform data rather than runtime discovery.
- Study notes: alarm support is “Y-alarm” only, not a generic multi-mode alarm block. This file is tightly coupled to the parent PMIC integration model.
