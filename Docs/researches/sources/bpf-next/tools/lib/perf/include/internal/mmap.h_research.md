# Research: sources/bpf-next/tools/lib/perf/include/internal/mmap.h

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/include/internal/mmap.h`
- Purpose: internal representation of perf event mmap rings and related operations.
- Important symbols: `struct perf_mmap`, `struct perf_mmap_param`, `PERF_SAMPLE_MAX_SIZE`, mmap lifecycle APIs and `perf_mmap__read_self()`.
- Dependencies: refcounting, internal cpumap, counts structures declared elsewhere.
- Integration role: abstraction used by `evsel` and `evlist` to share/read perf ring buffers, including overwrite mode and chained mmaps.
- Study notes: `event_copy` scratch buffer and `next` linkage suggest consumers can iterate shared mmaps; refcount is central for shared-output setups.
