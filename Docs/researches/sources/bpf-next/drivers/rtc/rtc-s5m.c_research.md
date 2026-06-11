# Research: sources/bpf-next/drivers/rtc/rtc-s5m.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-s5m.c`
RTC subdriver for Samsung PMIC families (`S5M8767`, `S2MPG10`, `S2MPS13/14/15`) built around variant-specific `s5m_rtc_reg_config` tables that describe time/alarm register ranges and UDR update semantics. Important code centers on `s5m8767_wait_for_udr_update()`, `s5m8767_rtc_set_time_reg()` / `s5m8767_rtc_set_alarm_reg()`, common raw encode/decode helpers, alarm start/stop by per-field enable-bit manipulation, and optional restart handling for `S2MPG10` via WTSR. Integration depends on Samsung MFD infrastructure, parent regmaps or dummy I2C RTC regmaps, optional wake-capable alarm IRQs, and PM sys-off hooks; risks include variant complexity concentrated in UDR masks, weekday decoding via `ffs()` conventions, and busy polling during update completion.
