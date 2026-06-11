# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_map.c`
- Purpose: verifies generic stack trace map operation, map-key consistency, raw-IP equivalence, and delete-on-lookup behavior.
- Important symbols: reads `control_map`, `stackid_hmap`, `stackmap`, `stack_amap`; after attach and sleep, disables collection, compares map key sets, then uses `bpf_map_lookup_and_delete_elem()` on `skel->bss->stack_id`.
- Dependencies: `stacktrace_map.skel.h` and map comparison helpers from the selftest framework.
- Integration role: canonical non-build-id stack map smoke test for attached BPF collection.
- Risks/study notes: relies on `sleep(1)` for event accumulation; assumes BPF side stores a valid `stack_id` into BSS.
