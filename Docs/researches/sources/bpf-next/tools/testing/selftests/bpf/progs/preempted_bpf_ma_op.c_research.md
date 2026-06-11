# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/preempted_bpf_ma_op.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/preempted_bpf_ma_op.c`
Purpose: exercise preempted memory-allocation operations over a large array of kptr-bearing values. `del_then_add_array()` uses `bpf_loop()` to clear then repopulate 512-element slices of `array`; four fentry programs operate on different quarters, with `nomem_err` recording allocation failure. Integration role is concurrency/allocator stress for `bpf_obj_new` plus `bpf_kptr_xchg`.
