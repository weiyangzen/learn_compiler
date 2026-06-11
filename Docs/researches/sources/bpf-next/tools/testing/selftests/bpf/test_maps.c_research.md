# Research: sources/bpf-next/tools/testing/selftests/bpf/test_maps.c

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_maps.c`
- Purpose: monolithic selftest binary for eBPF map behavior, covering CRUD semantics, iteration, per-CPU maps, queue/stack semantics, sockmap/map-in-map cases, reuseport arrays, access flags, large maps, and parallel stress.
- Important symbols/config:
  - Global `skips` and `map_opts`; `map_opts.map_flags` is toggled between `0` and `BPF_F_NO_PREALLOC` in `main()`, so the whole suite is rerun under both allocation modes.
  - `run_parallel()`/`__run_parallel()` fork child processes for concurrency tests.
  - Retry helpers `can_retry()`, `map_update_retriable()`, `map_delete_retriable()` back off on transient map update/delete failures in contested hash-map tests.
  - `run_all_tests()` is the core suite; extra map-specific tests are appended from `<map_tests/tests.h>`.
- Dependencies:
  - libbpf APIs: `bpf_map_create`, `bpf_map_update_elem`, `bpf_prog_attach`, `bpf_object__find_map_by_name`, `bpf_prog_test_load`, etc.
  - Local helpers/macros from `bpf_util.h`, `test_maps.h`, `testing_helpers.h`.
  - External BPF objects: `sockmap_parse_prog.bpf.o`, `sockmap_verdict_prog.bpf.o`, `sockmap_tcp_msg_prog.bpf.o`, `test_map_in_map*.bpf.o`.
- Integration role: validates kernel/userspace ABI for map syscalls and libbpf wrappers; exercises map types used elsewhere in selftests and verifies expected errno contracts.
- Risks:
  - Heavy reliance on `assert()` and `exit(1)` means the binary is fail-fast and not resilient to partial test continuation.
  - Many tests require kernel feature support, privileges, loopback networking, cgroups, or specific map/program types; skips are selective, not universal.
  - Global `map_opts` mutation and randomized delays can make failures mode-specific and timing-sensitive.
  - `test_sockmap()` and reuseport tests depend on live sockets and forked children; cleanup paths are complex.
- Study notes:
  - `test_hashmap*`, `test_arraymap*`, `test_queuemap`, `test_stackmap` encode the expected syscall semantics per map type.
  - `test_map_parallel()` is the best place to study concurrent update/delete expectations under `BPF_F_NO_PREALLOC`.
  - `test_map_in_map()` explicitly checks inner-map cleanup after load failure by scanning map IDs, which is useful for object lifetime analysis.
