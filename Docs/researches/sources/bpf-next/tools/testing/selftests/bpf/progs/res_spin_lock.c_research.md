# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/res_spin_lock.c`
Purpose: positive runtime coverage for resource spin locks (`bpf_res_spin_lock`). It tests AA detection on the same underlying map element, AB/BA ordering across global locks, and exhaustion of the held-lock tracking table with timeout fallback in `res_spin_lock_test_held_lock_max()`. Dependencies are `struct bpf_res_spin_lock`, IRQ/time helpers, and assumptions about `struct rqspinlock_held`; risk is timing-based behavior in the held-lock-max test.
