# Research: sources/bpf-next/drivers/rtc/rtc-lp8788.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-lp8788.c`
- Purpose: RTC subdriver for TI LP8788 MFD, exposing time and one selected alarm source.
- Important symbols/configuration: `struct lp8788_rtc`, alarm selector arrays (`addr_alarm_sec`, `addr_alarm_en`, masks/shifts), weekday bit conversions `_to_tm_wday()` / `_to_lp8788_wday()`, unlock sequence via `lp8788_rtc_unlock()`.
- Dependencies/integration: depends on LP8788 MFD services (`lp8788_read_multi_bytes`, `lp8788_write_byte`, `lp8788_update_bits`), platform IRQ resources, and IRQ-domain mapping from the parent MFD.
- Risks/study notes: weekday register is treated as read-only for time writes; `lp8788_set_alarm()` forcibly sets `alarm->enabled = 1` before programming enable bit; missing alarm IRQ resource only disables IRQ handling, not basic RTC timekeeping.
