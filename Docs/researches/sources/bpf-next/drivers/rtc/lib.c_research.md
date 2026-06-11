# Research: sources/bpf-next/drivers/rtc/lib.c

Source group: `group-003142-085986ad7053`
Grouped report: `Docs/researches/groups/group-003142-085986ad7053_research.md`

## `sources/bpf-next/drivers/rtc/lib.c`
- Purpose: common RTC date/time conversion and validation helpers shared by all RTC drivers.
- Important symbols: `rtc_month_days`, `rtc_year_days`, `rtc_time64_to_tm`, `rtc_valid_tm`, `rtc_tm_to_time64`, `rtc_tm_to_ktime`, `rtc_ktime_to_tm`.
- Dependencies/config: uses kernel time helpers (`mktime64`, `ktime_*`, `timespec64`) and exports most helpers with `EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL`.
- Integration role: almost every driver in this group relies on these helpers for translating between hardware register formats and `struct rtc_time`.
- Risks/study notes: `rtc_time64_to_tm()` is the most algorithmically dense piece here; it uses the March-based Neri/Schneider calendar transform and supports a very large date range. `rtc_valid_tm()` only accepts years `>= 1970` (`tm_year >= 70`), which matters for chips whose hardware epoch starts later.
