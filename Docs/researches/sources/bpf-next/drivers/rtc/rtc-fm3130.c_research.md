# Research: sources/bpf-next/drivers/rtc/rtc-fm3130.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-fm3130.c`
Purpose: I2C RTC driver for Ramtron FM3130 with time, alarm programming, and chip mode management. Important symbols: control bits `FM3130_RTC_CONTROL_BIT_*`, mode helper `fm3130_rtc_mode()`, prebuilt `i2c_msg` arrays in `struct fm3130`, validity flags `data_valid`/`alarm_valid`, and probe-time register sanitation. Dependencies/integration: SMBus byte ops plus raw `i2c_transfer()`, RTC core. Risks/study notes: there is no IRQ request or handler, so alarm enablement only programs hardware and never reports `rtc_update_irq()` events; probe’s “alarm registers sanity check” mistakenly validates the RTC registers instead of the alarm registers; many write paths ignore individual SMBus return codes.
