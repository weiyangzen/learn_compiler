# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_ma.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_bpf_ma.c`
Allocator stress test for `bpf_obj_new_impl()` and `bpf_percpu_obj_new_impl()` across many BTF-sized objects stored as kptrs/percpu_kptrs in arrays. Macro-generated maps and `CALL_BATCH_*` helpers drive batch allocate/free paths, making this file about allocator refill/free behavior, BTF-ID-driven object creation, and cleanup via `bpf_kptr_xchg()`.
