# Research: sources/bpf-next/drivers/rtc/rtc-rzn1.c

Source group: `group-003148-cea3b36bf1f3`
Grouped report: `Docs/researches/groups/group-003148-cea3b36bf1f3_research.md`

## `sources/bpf-next/drivers/rtc/rtc-rzn1.c`
MMIO/platform RTC driver for Renesas RZ/N1, supporting time, alarm, and optionally offset correction depending on whether the hardware runs in `SUBU` mode or external-clock `SCMP` mode. The distinctive logic is alarm handling split between a minute-level alarm IRQ and an optional 1 Hz “pps” IRQ for second-level completion, protected by `ctl1_access_lock`, plus runtime PM and xtal-rate-dependent mode selection in probe. Study notes: alarms are limited to one week ahead (`alarm_offset_max = 7 * 86400`), weekday conversion for alarms is derived from current time rather than absolute calendar recomputation, and offset support disappears when non-32768 Hz xtal mode forces `SCMP`.
