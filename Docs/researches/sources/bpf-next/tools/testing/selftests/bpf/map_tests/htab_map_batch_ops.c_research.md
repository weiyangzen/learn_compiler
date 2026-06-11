# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/htab_map_batch_ops.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/htab_map_batch_ops.c`
Exercises hash/percpu-hash batch update, lookup, delete, and lookup-and-delete semantics. Important flow is `map_batch_update()`, `map_batch_verify()`, and `__test_map_lookup_and_delete_batch()` which covers empty-map behavior, zero-count behavior, full-count scans, and stepped operations with `ENOSPC` fallback handling. Dependencies include `bpf_util.h` percpu helpers and libbpf batch map APIs. Risks/study notes: hash batch iteration order is unspecified, so correctness is value-based not order-based; code explicitly tolerates `ENOSPC` when provided buffers are too small.
