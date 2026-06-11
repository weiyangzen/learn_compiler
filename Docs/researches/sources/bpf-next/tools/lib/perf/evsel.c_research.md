# Research: sources/bpf-next/tools/lib/perf/evsel.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/evsel.c`
- Purpose: per-event implementation for opening perf events, managing fd/mmap matrices, reading counts, sample-ID storage, and enable/disable/filter ioctls.
- Important symbols: `perf_evsel__new/init/exit/delete`, `alloc_fd/open/close/mmap/read/enable/disable/apply_filter`, `perf_evsel__alloc_id/free_id`, `perf_sample_id__get_period_storage()`.
- Dependencies: `perf_event_open` syscall, `xyarray`, `perf_mmap`, public CPU/thread maps, kernel perf read-format semantics, and internal linked/hlist storage.
- Integration role: low-level event abstraction consumed by `evlist`; each evsel owns attr, cpu/thread scope, per-cpu-thread fds, and optionally mmap/read metadata.
- Risks/study notes: grouped read path only returns leader values; static fallback empty cpu/thread maps hide NULL inputs; read-format parsing is sensitive to exact kernel ordering; per-thread period bookkeeping depends on sample-type and inherit flags.
