# Research: sources/bpf-next/drivers/rtc/rtc-max8925.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-max8925.c`
- Purpose: MAX8925 PMIC RTC subdriver with BCD-like packed time conversions and alarm0 support.
- Important symbols/configuration: custom decimal packing in `tm_calc()` / `data_calc()` rather than `bcd2bin`; alarm enable/control through `MAX8925_ALARM0_CNTL` and IRQ mask/status registers.
- Dependencies/integration: parent MAX8925 chip’s I2C helpers, platform IRQ, RTC core, PM hooks altering parent `wakeup_flag`.
- Risks/study notes: alarm enable state depends on both IRQ mask and alarm control register; IRQ handler disables alarm0 except “1SEC” mode by clearing `0x7f`; code uses raw decimal nibble math, so register format is chip-specific and worth comparing carefully against datasheet when modifying.
