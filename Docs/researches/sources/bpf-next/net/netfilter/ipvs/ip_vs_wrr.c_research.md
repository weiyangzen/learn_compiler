# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_wrr.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_wrr.c`
Implements weighted round robin (`wrr`) using per-service state `ip_vs_wrr_mark` containing current dest, current weight threshold, max weight, and gcd decrement step. Core functions compute gcd/max (`ip_vs_wrr_gcd_weight`, `ip_vs_wrr_max_weight`), maintain state on destination changes, and schedule by cycling through destinations while decrementing `cw`; the implementation deliberately adjusts `mw` so the final pass reaches `cw == 1`, catching transient weights below the gcd. Dependencies are on destination list order, `sched_lock`, atomic weights, and RCU teardown. Main risks are state-machine subtlety during concurrent weight updates and overload handling, but the file documents those corner cases unusually well.
