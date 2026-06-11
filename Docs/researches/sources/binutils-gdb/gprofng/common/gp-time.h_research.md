# Research: sources/binutils-gdb/gprofng/common/gp-time.h

Source group: `group-000456-1aa00e272930`
Grouped report: `Docs/researches/groups/group-000456-1aa00e272930_research.md`

## `sources/binutils-gdb/gprofng/common/gp-time.h`
- Purpose: small portability layer for high-resolution time types and APIs.
- Important symbols/config: `hrtime_t` is `long long`; `timestruc_t` aliases `struct timespec`; `ITIMER_REALPROF` is mapped to `ITIMER_PROF`; `NANOSEC` and `MICROSEC` provide unit constants; exported APIs are `gethrtime()` and `gethrvtime()`.
- Dependencies: pulls in `<sys/time.h>` and relies on `struct timespec` being available from system headers.
- Integration role: shared timing abstraction used by hardware-counter code and likely broader collector/profiler logic for timestamps and overflow pacing.
- Risks: the header declares but does not define `gethrtime`/`gethrvtime`; correctness depends on platform-specific implementations. `hrtime_t` width/sign assumptions are baked into arithmetic elsewhere.
- Study notes: important mainly because `Hwcentry.min_time` and overflow timestamps in HWC code are expressed in this type.
