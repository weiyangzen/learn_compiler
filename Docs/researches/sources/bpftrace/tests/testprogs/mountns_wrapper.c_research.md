# Research: sources/bpftrace/tests/testprogs/mountns_wrapper.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/mountns_wrapper.c`
Purpose: simpler mount-namespace wrapper without `pivot_root`. Important symbols: `unshare(CLONE_NEWNS)`, private mount propagation, bind-mount of the testprog directory, then `execv()` of the relocated path. Integration role: validates namespace-aware executable/path discovery for uprobes and USDT.
