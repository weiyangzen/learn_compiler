# Research: sources/bpf-next/include/linux/jiffies.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/jiffies.h`
- Purpose: central kernel timebase header for tick frequency constants, wrap-safe jiffies comparisons, and conversions between jiffies and wall-clock-style units.
- Important symbols/config:
  - Tick constants: `HZ`, `SHIFT_HZ`, `LATCH`, `TICK_USEC`, `MAX_JIFFY_OFFSET`, `INITIAL_JIFFIES`.
  - State: `jiffies`, `jiffies_64`, `get_jiffies_64()`.
  - Wrap-safe comparisons: `time_after*`, `time_before*`, `time_in_range*`, `time_is_*_jiffies*`.
  - Conversions: `jiffies_to_msecs/usecs/nsecs`, `msecs_to_jiffies`, `usecs_to_jiffies`, `secs_to_jiffies`, `timespec64_to_jiffies`.
- Dependencies: generated timing constants, `HZ` from `<asm/param.h>`, vdso jiffies declarations, typecheck/build helpers, time/timex headers.
- Integration role: foundational time arithmetic API for drivers, scheduler-adjacent code, timers, and proc/sysctl interfaces.
- Risks:
  - direct `jiffies` arithmetic without `time_after*()` breaks on wrap;
  - `jiffies_64` is non-atomic on 32-bit, so direct reads are unsafe;
  - conversion helpers intentionally saturate to `MAX_JIFFY_OFFSET`, which matters for timeout semantics.
- Study notes: much of the complexity is compile-time specialization for common `HZ` values to avoid runtime divisions.
