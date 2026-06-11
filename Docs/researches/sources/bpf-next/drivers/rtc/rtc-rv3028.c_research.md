# Research: sources/bpf-next/drivers/rtc/rtc-rv3028.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rv3028.c`
Regmap-based I2C RTC driver for Micro Crystal RV3028 with a broad feature surface: time/alarm, IRQ handling, offset calibration, backup-switch mode, timestamp sysfs, battery-backed NVRAM, EEPROM-backed nvmem, trickle-charge configuration, and optional `COMMON_CLK` clock-output registration. The core mechanics are `rv3028_enter_eerd()`/`rv3028_exit_eerd()` plus `rv3028_update_cfg()` for EEPROM-backed config writes, `rv3028_handle_irq()` for AF/TF/UF/EVF dispatch, and dedicated nvmem backends for RAM vs EEPROM. Study points are the device properties `trickle-resistor-ohms` and `aux-voltage-chargeable`, the minute-rounded alarm programming, and the fact that many config writes are stateful EEPROM transactions with poll/sleep timing rather than plain register writes.
