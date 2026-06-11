# Research: sources/bpf-next/tools/thermal/lib/uptimeofday.c

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/uptimeofday.c`
- Purpose: compute a stable “time since boot” wall-clock in milliseconds and provide millisecond-to-timespec conversion.
- Important symbols: globals `__offset`, `__tv`; `uptimeofday_init()`, `getuptimeofday_ms()`, `msec_to_timespec()`.
- Dependencies: `sysinfo()`, `gettimeofday()`.
- Integration role: timestamp source for thermometer output and timer configuration helpers.
- Risks: uses `gettimeofday()` and a boot-time offset, so wall-clock adjustments after initialization can skew readings.
- Study notes: timestamps are intended to be monotonic-ish boot-relative values, not absolute UTC time.
