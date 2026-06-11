# Research: sources/bpf-next/tools/testing/selftests/damon/access_memory_even.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/access_memory_even.c`
Purpose: synthetic workload that allocates multiple regions and continuously touches only even-numbered ones. Important symbols: argv `<number> <size>`, infinite loop, and `if (i % 2 == 0) memset(...)`. Dependencies: libc allocation only. Integration role: used by DAMON tests that want a stable “hot even / cold odd” region pattern to observe merging and tried-region accounting. Risks: infinite loop with no cleanup and no allocation checks; intended strictly as a spawned helper. Study notes: this workload is simpler than `access_memory.c` and is aimed at spatial, not temporal, differentiation.
