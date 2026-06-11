# Research: sources/bpf-next/net/core/gen_estimator.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/gen_estimator.c`
Purpose: timer-driven EWMA rate estimator over byte/packet counters, intended for traffic-control style load estimation rather than precise accounting. Important symbols: `struct net_rate_estimator` stores source stats pointers, EWMA/interval logs, last counter snapshots, seqcount-protected averages, and timer state; `gen_new_estimator()` validates TLV config, snapshots counters, optionally carries forward old averages, and arms the timer; `est_timer()` periodically computes delta rates and updates `avbps`/`avpps`; `gen_estimator_read()` exposes a seqcount-consistent 64-bit sample. Dependencies/config: depends on `gnet_stats_basic_sync`, optional per-CPU counters, RCU publication, timer API, and netlink attribute encoding of `struct gnet_estimator`; valid intervals are `-2..3`, EWMA log `1..30`. Integration role: shared backend for `gen_stats.c` and qdisc/class stats reporting. Risks/study notes: estimator accuracy depends on polling interval and delayed timers; `running`/locking rules matter for safe counter reads; replacement reuses prior smoothed values, so transient history intentionally survives config changes.
