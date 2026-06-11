# Research: sources/bpf-next/include/linux/ktime.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/ktime.h`
- Purpose: nanosecond-resolution kernel time type helpers and conversions around `ktime_t`.
- Important symbols/config: arithmetic is mostly macro-based (`ktime_add`, `ktime_sub`, `ktime_add_ns`, etc.). Conversion helpers include `ktime_set()`, `timespec64_to_ktime()`, `ktime_to_timespec64()`, `ktime_to_ns/us/ms()`, delta helpers, and `ns/us/ms_to_ktime()`. Safe addition is exposed as `ktime_add_safe()`.
- Integration role: this is a fundamental time-manipulation layer used across timers, sched, and timekeeping-facing code.
- Risks/study notes: overflow handling is mixed: plain `ktime_add()` is simple arithmetic, while `ktime_add_unsafe()` explicitly allows overflow and `ktime_add_safe()` exists for checked addition. `ktime_divns()` has distinct 32-bit vs 64-bit implementations and explicitly rejects/warns on negative divisors. The final include of `<linux/timekeeping.h>` means this is not a minimal standalone type header.
