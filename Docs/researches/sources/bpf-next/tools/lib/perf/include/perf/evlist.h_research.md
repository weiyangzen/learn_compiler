# Research: sources/bpf-next/tools/lib/perf/include/perf/evlist.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/evlist.h`
Public API for `perf_evlist`, a container/orchestrator over multiple `perf_evsel` instances, exposing lifecycle (`new/delete/open/close`), enable/disable, mmap/poll, leader assignment, and iteration macros. It depends on opaque `perf_evsel`, CPU/thread maps, and `perf_mmap`; study this as the higher-level coordination layer above per-event handles, with correctness depending on map setup and leader/group semantics done elsewhere.
