# Research: sources/bpf-next/tools/perf/tests/mmap-thread-lookup.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/mmap-thread-lookup.c`
- Purpose: ensures synthesized thread/mmap events populate per-thread map lookups correctly for multiple live threads.
- Key symbols: each thread creates an executable anonymous `mmap` and records its TID; `synth_all()` and `synth_process()` drive the two synthesis paths; `mmap_events()` then resolves each thread with `thread__find_map` using an address inside its mapping.
- Dependencies/integration: exercises `perf_event__synthesize_threads`, `perf_event__synthesize_thread_map`, `perf_event__process`, host `machine` creation, and per-thread map search.
- Risks/study notes: concurrent setup is coordinated through pipes and a global `go_away`; correctness depends on all thread mmaps existing during synthesis, which this harness enforces.
