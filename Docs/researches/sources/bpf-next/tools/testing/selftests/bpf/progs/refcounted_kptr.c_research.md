# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/refcounted_kptr.c`
Purpose: comprehensive positive coverage for refcounted objects used across rbtree, list, and map kptr storage. It defines multiple roots/locks plus `stashed_nodes`, then macro-generates many read/remove scenarios, tests list edge APIs, wrong-owner setups, sleepable rbtree usage, and a percpu-hash refcount observation helper using `probe_read_refcount()`. Dependencies are intrusive collection APIs, `bpf_refcount_acquire`, `bpf_kptr_xchg`, optional explicit RCU locking, and careful `bpf_obj_drop`; risk/study note: ownership transitions are subtle and this file is the densest reference for them.
