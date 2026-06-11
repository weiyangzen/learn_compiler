# Research: sources/bpf-next/include/linux/timekeeping.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timekeeping.h`
- Purpose: public kernel timekeeping API for getting current time in multiple domains/formats and for some settime/crosstimestamp operations.
- Important symbols: `ktime_get*`, `ktime_get_real*`, `ktime_get_boottime*`, `ktime_get_clocktai*`, raw/coarse/fast variants, `do_settimeofday64()`, auxiliary clock helpers, `struct system_time_snapshot`, `system_device_crosststamp`, `system_counterval_t`, crosstimestamp and persistent-clock APIs.
- Dependencies: errno, clocksource IDs, `ktime.h`, POSIX aux clock config.
- Integration role: canonical access layer used throughout the kernel by schedulers, filesystems, networking, drivers, and timestamping code.
- Risks/study notes: many inline helpers are thin wrappers over a small core set of functions; callers must choose the correct clock domain carefully because suspend inclusion, NTP adjustments, and wall-clock semantics differ.
