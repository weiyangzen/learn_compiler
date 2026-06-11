# Research: sources/bpf-next/tools/testing/selftests/resctrl/fill_buf.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/fill_buf.c`
Purpose: provides the default in-process memory benchmark used by several resctrl tests. It is tuned to generate cache and memory traffic while resisting prefetcher artifacts.

Important symbols/configuration: cacheline size constants (`CL_SIZE=64`, `PAGE_SIZE`, `MB`) and prime stride `FILL_IDX_MULT=23`. Key functions are `mem_flush()`, `fill_cache_read()`, `alloc_buffer()`, and `get_fill_buf_size()`.

Dependencies/integration: depends on global `value_sink` from `resctrl_tests.c` to prevent optimization, and on `get_cache_size()` from `resctrlfs.c`. It is reused by MBM/MBA/CMT and CAT when no external benchmark is supplied.

Risks: `posix_memalign()` error handling checks `ret < 0`, but POSIX returns positive error codes, so allocation failure can slip through incorrectly. The busy-loop mode in `fill_cache_read(..., false)` intentionally never returns until killed.

Study notes: the benchmark is deliberately read-heavy and uses irregular half-cacheline stepping to reduce hardware prefetch interference.
