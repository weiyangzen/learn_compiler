# Research: sources/bpf-next/drivers/rtc/rtc-pcf8523.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf8523.c`
- Purpose: I2C RTC driver for `PCF8523`/`RV8523`, supporting time, minute-resolution alarms, drift offset calibration, backup-switch mode control, quartz load selection, and wake IRQs.
- Important symbols/config: register block starts at `CONTROL1/2/3`; `PCF8523_CONTROL3_PM` encodes backup-switch behavior; `pcf8523_rtc_ops` includes `param_get/set` for `RTC_PARAM_BACKUP_SWITCH_MODE` and `read/set_offset`.
- Dependencies: `regmap`, RTC core, OF property `quartz-load-femtofarads`, PM wake IRQ helpers.
- Integration role: `pcf8523_probe()` sets capacitance, clears standby power mode if oscillator-stop is set, configures timer/clkout register `0x0f` when IRQ is present, and registers wakeup support.
- Risks: `pcf8523_rtc_set_alarm()` allocates `u8 regs[5]`, initializes only four entries, then bulk-writes `sizeof(regs)` starting at `PCF8523_REG_MINUTE_ALARM`; that appears to write one unintended byte past the 4 alarm registers and uses uninitialized data.
- Study notes: this driver explicitly treats oscillator-stop and STOP bit as invalid-time conditions. Backup-switch mapping is richer than many RTC drivers and is worth comparing with `pcf2127`’s similar `RTC_PARAM_BACKUP_SWITCH_MODE` handling.
