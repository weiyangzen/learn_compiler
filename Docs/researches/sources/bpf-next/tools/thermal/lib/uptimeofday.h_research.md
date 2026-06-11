# Research: sources/bpf-next/tools/thermal/lib/uptimeofday.h

Source group: `group-004677-ee7247c8818d`
Grouped report: `Docs/researches/groups/group-004677-ee7247c8818d_research.md`

## `sources/bpf-next/tools/thermal/lib/uptimeofday.h`
- Purpose: declarations for uptime/timespec helpers.
- Important symbols: `uptimeofday_init()`, `getuptimeofday_ms()`, `msec_to_timespec()`.
- Dependencies: sysinfo/time headers.
- Integration role: common utility API for thermal tools.
- Study notes: `msec_to_timespec()` is reused by timerfd setup paths.
