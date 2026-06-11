# Research: sources/binutils-gdb/gprofng/libcollector/gethrtime.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/gethrtime.c`
Purpose: Provide the collector’s high-resolution monotonic clock function pointer.

Important symbols/configuration:
- `linux_gethrtime()` uses `clock_gettime`.
- Prefers `CLOCK_MONOTONIC_RAW` when available, else `CLOCK_MONOTONIC`.
- Exports writable function pointer:
  - `hrtime_t (*__collector_gethrtime)() = linux_gethrtime;`

Dependencies:
- `<time.h>`
- `gp-time.h` for `hrtime_t`.

Integration role:
- Common time source used across packet stamping, timer scheduling, size-management timeouts, and profiler event sequencing.

Risks:
- Function-pointer indirection implies other code may replace the clock source; that increases flexibility but also hidden coupling.
- No error logging on `clock_gettime` failure; returns `0`.

Study notes:
- This file is intentionally tiny but central: many other modules call `__collector_gethrtime` directly or via `collector_interface->getHiResTime`.
