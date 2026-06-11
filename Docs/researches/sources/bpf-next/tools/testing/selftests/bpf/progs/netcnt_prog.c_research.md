# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/netcnt_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/netcnt_prog.c`
Purpose: cgroup skb traffic counter with per-CPU aggregation and simple bandwidth gate. `percpu_netcnt` and `netcnt` store packet/byte counts, and `bpf_nextcnt()` periodically folds percpu values into shared storage then compares byte growth against `MAX_BPS` over elapsed time. Study note: correctness depends on layout from `netcnt_common.h`; risk is rate estimation is coarse and uses relaxed sync primitives suited for selftest, not precise accounting.
