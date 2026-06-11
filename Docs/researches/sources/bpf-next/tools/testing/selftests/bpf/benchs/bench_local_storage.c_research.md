# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_local_storage.c`
- Purpose: compares task-local storage lookup behavior against a hashmap control, with sequential vs interleaved access patterns intended to expose cache/list behavior cliffs.
- Important symbols: CLI args `nr_maps` and `hashmap_nr_keys_used`, limits `MAX_NR_MAPS` / `HASHMAP_SZ`, `prepopulate_hashmap()`, shared `__setup()`, three setup variants, `measure()`, and the three exported `bench_local_storage_*` descriptors.
- Dependencies/integration: consumes `local_storage_bench.skel.h`, libbpf map-in-map creation APIs, BTF IDs from the inner map template, and the bench framework’s reporting hooks `local_storage_report_progress/final`.
- Risks/study notes: comments explicitly say constants must stay in sync with the BPF side. `__setup()` creates many inner maps and attaches one BPF program but does not retain attach links for teardown, so the benchmark assumes process-lifetime cleanup.
