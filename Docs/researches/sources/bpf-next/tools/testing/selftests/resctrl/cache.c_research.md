# Research: sources/bpf-next/tools/testing/selftests/resctrl/cache.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/cache.c`
Purpose: shared cache/perf helpers for CAT/CMT-style tests. It abstracts perf event setup, LLC occupancy reads, and result formatting.

Important symbols/configuration: global `llc_occup_path[1024]` is the current resctrl measurement file target. Key helpers are `perf_event_attr_initialize()`, `perf_open()`, `perf_event_measure()`, `measure_llc_resctrl()`, and `show_cache_info()`.

Dependencies/integration: depends on `resctrl.h` APIs including `perf_event_open`, `ksft_*` logging, and the shared `struct perf_event_read`. Used by cache tests rather than being a runnable test itself.

Risks: `perf_open()` ignores the return of `perf_event_reset_enable(pe_fd)`, so a failed reset/enable still returns a seemingly valid fd. Result file parsing/writing elsewhere assumes the exact `Pid: ... llc_value: ...` shape emitted here.

Study notes: this file bridges two measurement sources: hardware perf cache misses and resctrl filesystem occupancy.
