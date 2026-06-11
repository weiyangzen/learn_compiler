# Research: sources/bpf-next/tools/lib/perf/cpumap.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/cpumap.c`
- Purpose: refcounted CPU map implementation for libperf, including parsing, set algebra, and special handling for “any CPU” (`-1`).
- Important symbols: `perf_cpu_map__new*`, `get/put`, `merge`, `intersect`, `idx`, `equal`, `min/max`, internal helpers for sysfs/sysconf discovery and trimmed allocation.
- Dependencies: public/internal cpumap headers, refcounting, `sysfs__read_str`, sorting via `qsort`, RC-check indirection macros.
- Integration role: foundational topology object shared by `evsel` and `evlist` to decide where events open and mmaps allocate.
- Risks/study notes: empty map is encoded as `NULL` while dummy any-CPU map is a single `-1` entry; parsing rejects duplicates and malformed ranges; `perf_cpu_map__nr(NULL)` intentionally returns `1`, which makes API semantics non-obvious.
