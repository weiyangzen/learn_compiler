# Research: sources/bpf-next/include/net/pkt_sched.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/pkt_sched.h`
- Purpose: common qdisc scheduler definitions, psched time model, watchdog API, qdisc registration, lookup, and offload-option structures for many schedulers.
- Important symbols: `psched_time_t`, `PSCHED_*` macros, `struct qdisc_watchdog`, `qdisc_run`, registration helpers, `psched_mtu`, and offload structs for CBS/ETF/MQPRIO/TAPRIO/TBF/FIFO/ETS/RED/GRED/PRIO/root.
- Dependencies: jiffies, ktime, netdevice, qdisc core, net namespace, UAPI `pkt_sched.h`.
- Integration role: foundational helper/API layer for qdisc implementations and netdevice driver qdisc offload hooks.
- Risks/study notes: psched is a tick-shifted nanosecond model, not raw ns; some offload helpers are only meaningful if corresponding configs are enabled; `qdisc_priv` uses `_Generic`, so compile-time type matters.
