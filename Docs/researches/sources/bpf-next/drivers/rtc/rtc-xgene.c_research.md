# Research: sources/bpf-next/drivers/rtc/rtc-xgene.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-xgene.c`
Purpose: MMIO RTC driver for APM X-Gene SoCs with basic time/alarm support and clock-gated suspend behavior.

Important symbols/configuration:
- Key registers: `RTC_CCVR`, `RTC_CMR`, `RTC_CLR`, `RTC_CCR`, `RTC_STAT`, `RTC_EOI`.
- `struct xgene_rtc_dev` stores MMIO base, clock handle, wake/IRQ state, and registered RTC.
- Alarm enable toggles `RTC_CCR_IE` and `RTC_CCR_MASK`.
- Time and alarm are handled as raw 32-bit second counters.

Dependencies:
- Platform MMIO/IRQ APIs, common clock framework, OF match `apm,xgene-rtc`.

Integration role:
- Thin wrapper over a simple SoC RTC block.
- Probe enables the clock, turns on RTC via `RTC_CCR_EN`, registers IRQ, and exposes wakeup support.

Risks:
- `xgene_rtc_read_alarm()` does not read `RTC_CMR`; it returns epoch time and only reports enable state.
- Suspend/resume restores alarm enable state only for non-wakeup case.
- Driver stores only `range_max`, not a minimum or explicit alarm persistence semantics.

Study notes:
- `xgene_rtc_set_time()` notes a one-second delayed visibility after writing `RTC_CLR`.
- Wake and non-wake suspend paths diverge: one keeps IRQ wake armed, the other disables clock and alarm.
