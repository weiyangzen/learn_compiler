# Research: sources/bpf-next/tools/lib/perf/evlist.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/perf/evlist.c`
- Purpose: manages collections of `perf_evsel` objects, propagates CPU/thread maps, opens/closes/enables/disables events, sets up mmap rings, and tracks sample IDs.
- Important symbols: `perf_evlist__init/add/remove/delete/set_maps/open/close/mmap/poll`, map propagation helpers, ID hash functions, per-thread/per-cpu mmap orchestration.
- Dependencies: list/hash/fdarray utilities, `perf_evsel`, `perf_mmap`, `perf_cpu_map`, `perf_thread_map`, ioctl constants, and `xyarray`-based FD/sample tables.
- Integration role: high-level coordinator for perf sessions; normalizes per-event CPU/thread scope, allocates shared pollfd arrays, and wires perf mmap buffers plus ID lookup tables.
- Risks/study notes: map propagation mutates/removes evsels with empty effective CPU sets; handling of “any CPU” vs system-wide is nuanced; mmap ownership/refcount rules are subtle, especially when sharing outputs across events.
