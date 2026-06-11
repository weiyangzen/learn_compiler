# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/map_percpu_stats.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/map_percpu_stats.c`
Tests map element counting and iterator-based stats across hash, percpu-hash, LRU, and hash-of-maps variants, including batch/non-batch deletion. Key components are threaded upsert stress (`patch_map_thread`, `upsert_elements`), iterator-driven counting via `map_percpu_stats.skel.h`, and post-operation consistency checks between `bpf_map_get_next_key` counting and BPF iterator output. Dependencies include generated skeleton `map_percpu_stats.skel.h`, map creation options, and retriable update logic from helpers. Risks: concurrency makes exact inserted count unreliable for LRU maps and non-preallocated percpu maps can return transient `ENOMEM`, which the test explicitly retries around.
