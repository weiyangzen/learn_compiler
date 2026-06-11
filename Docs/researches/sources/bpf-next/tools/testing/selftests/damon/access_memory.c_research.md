# Research: sources/bpf-next/tools/testing/selftests/damon/access_memory.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/access_memory.c`
Purpose: synthetic workload generator for DAMON tests that allocates N regions and repeatedly writes them for configurable time slices. Important symbols: `enum access_mode`, args `<number> <size> <time> [repeat]`, and the per-region `memset()` loop gated by `clock()`. Dependencies: libc allocation and timing only. Integration role: child workload for Python DAMON tests that need predictable region-level access patterns. Risks: no allocation failure checks, no frees, and `clock()` measures CPU time rather than wall clock; suitable for short-lived test helpers only. Study notes: in default mode each region gets one timed burst; `repeat` makes the whole sequence cycle indefinitely.
