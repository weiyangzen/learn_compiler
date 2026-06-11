# Research: sources/bpftrace/tests/testprogs/fentry_args.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/fentry_args.c`
Purpose: loops on `syscall(__NR_bpf, cmd, &attr, size)` with user-supplied command/size. Integration role: synthetic syscall source for `fentry` argument capture tests. Risk: spins forever on valid invocation; test harness must terminate it.
