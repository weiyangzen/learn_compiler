# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_and_delete.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/lookup_and_delete.c`
- Purpose: covers `bpf_map__lookup_and_delete_elem()` semantics for hash, percpu hash, LRU hash, and LRU percpu hash maps.
- Important symbols/config: `setup_prog()` mutates skeleton map type/max entries before load; `fill_values()` and `fill_values_percpu()` seed maps; `trigger_tp()` uses a tracepoint-triggered BPF program to insert a new key/value for LRU eviction tests.
- Dependencies/integration: uses `test_lookup_and_delete.skel.h`, `SYS_getpgid` trigger, and direct map syscalls for lookup/delete verification.
- Risks/study notes: LRU tests deliberately rely on eviction of key `1` when inserting key `3`; percpu cases verify one-value-per-CPU shape versus only-current-CPU mutation.
