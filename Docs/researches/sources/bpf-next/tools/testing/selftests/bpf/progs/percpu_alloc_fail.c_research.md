# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_fail.c`
Purpose: negative verifier/allocator cases for percpu objects. Each `test_array_map_*` is annotated with expected failure text for illegal store to referenced kptr, type mismatch on `bpf_kptr_xchg`, misuse of `bpf_this_cpu_ptr`, wrong drop helper, unsupported struct contents, special fields, and oversize structs. Study note: this file is valuable as a compact rulebook for percpu object constraints.
