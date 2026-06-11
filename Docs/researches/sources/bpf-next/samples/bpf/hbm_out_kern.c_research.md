# Research: sources/bpf-next/samples/bpf/hbm_out_kern.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/hbm_out_kern.c`
Credit-based cgroup egress HBM program: charges packet length against a per-cgroup virtual queue credit bucket, replenishes credits from elapsed time under a spinlock, optionally updates rate from `queue_stats`, then marks/drops/CWRs packets according to credit thresholds. It shares parsing/stats helpers with the EDT variant but uses `credit`/`lasttime` instead of `skb->tstamp`. Integration role is the default kernel-side enforcer driven by `hbm.c`. Risks are threshold tuning and rollback behavior (`credit` refund on drop), plus the usual dependence on transport metadata and ECN helper success.
