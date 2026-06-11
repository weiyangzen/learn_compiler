# Research: sources/bpf-next/include/linux/timekeeper_internal.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/timekeeper_internal.h`
- Purpose: internal-only timekeeper state definitions used by core timekeeping and VDSO update code.
- Important symbols: `enum timekeeper_ids`, `struct tk_read_base`, `struct timekeeper`, VDSO update hooks `update_vsyscall()`, `vdso_time_update_aux()`.
- Dependencies: clocksource, jiffies, time types, optional POSIX aux clocks and generic time-vsyscall config.
- Integration role: encapsulates both fast-read bases and slower update-state for realtime/monotonic/raw/boottime/TAI/AUX clocks.
- Risks/study notes: comments document cacheline layout and intended hot-path access patterns, so struct layout is performance-critical; this is not a stable external interface and the header explicitly warns against casual inclusion.
