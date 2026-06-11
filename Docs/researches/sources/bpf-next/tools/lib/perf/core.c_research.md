# Research: sources/bpf-next/tools/lib/perf/core.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/core.c`
- Purpose: minimal libperf initialization and logging backend.
- Important symbols: `libperf_print()`, `libperf_init()`, static `__libperf_pr`, default printer `__base_pr()`.
- Dependencies: `stderr`, `sysconf(_SC_PAGE_SIZE)`, public `perf/core.h`, and internal global `page_size`.
- Integration role: centralizes library logging callback selection and initializes page size used by mmap-related code.
- Study notes: if caller passes `NULL` to `libperf_init`, printing effectively disables; global `page_size` must be initialized before mmap sizing logic elsewhere.
