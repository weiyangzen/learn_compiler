# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_array.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_array.c`
Purpose: cover percpu kptr allocation, update, iteration, destruction, and related map types. Key symbols are `array` storing `struct elem { sum; __percpu_kptr *pc; }`, globals `nr_cpus/my_pid/cpu0_field_d/sum_field_c`, the `test_array_map_*` fentry programs, a `percpu` array map updated with a 64-bit literal, and `percpu_cgroup_storage` touched from cgroup skb. Dependencies include `bpf_percpu_obj_new`, `bpf_per_cpu_ptr`, `bpf_this_cpu_ptr`, `bpf_kptr_xchg`, `bpf_for`, and RCU ksms; risk/study note: it mixes success-path semantics and race-handling patterns, especially in `test_array_map_10`.
