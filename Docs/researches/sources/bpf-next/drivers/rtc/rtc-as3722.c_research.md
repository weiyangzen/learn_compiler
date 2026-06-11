# Research: sources/bpf-next/drivers/rtc/rtc-as3722.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/rtc-as3722.c`
- Purpose: AMS AS3722 PMIC RTC driver with basic time/alarm support and IRQ masking by Linux rather than hardware register toggling.
- Important symbols: `as3722_rtc`; `as3722_time_to_reg`/`as3722_reg_to_time`; time/alarm ops; `as3722_rtc_alarm_irq_enable`; `as3722_alarm_irq`.
- Dependencies/config: uses AS3722 block read/write/update helpers, platform IRQ, and PM wake handling.
- Integration role: enables RTC and alarm wakeup in PMIC control register at probe, registers RTC device, and services alarm IRQs through `rtc_update_irq`.
- Risks/study notes: `alarm_irq_enable` only enables/disables the Linux IRQ line, not a hardware alarm-enable bit, so hardware behavior is mostly controlled by programmed alarm registers and probe-time PMIC config. Time range starts at year 2000 in software.
