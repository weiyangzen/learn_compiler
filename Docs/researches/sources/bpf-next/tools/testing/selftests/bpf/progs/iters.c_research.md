# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters.c`
Purpose: broad open-coded numeric iterator testbed plus verifier-state regression coverage. Important symbols include `bpf_iter_num_new/next/destroy`, `bpf_for`, `bpf_repeat`, `MY_PID_GUARD`, maps `amap`/`hash_map`, stack arrays, global iterator `global_it`, and many `__naked` asm programs targeting convergence, precision/read marks, checkpoint eviction, stack-slot typing, and delayed state marking bugs. Integration role: this is the main “iterator semantics and verifier convergence” corpus; study it by separating normal iterator usage patterns from the state-pruning regressions near the end.
