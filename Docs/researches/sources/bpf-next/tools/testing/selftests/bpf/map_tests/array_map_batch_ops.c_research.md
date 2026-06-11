# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/array_map_batch_ops.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/array_map_batch_ops.c`
Userspace selftest for batch update and batch lookup on array and percpu-array maps. Core helpers are `map_batch_update()`, `map_batch_verify()`, and `__test_map_lookup_and_update_batch()`, which exercise varying batch step sizes and validate deterministic key/value relationships. It depends on libbpf batch APIs and `libbpf_num_possible_cpus()` for percpu sizing. Study note: arrays are simple because iteration order is stable; this file intentionally does not cover deletion since array map keys always exist once map is created.
