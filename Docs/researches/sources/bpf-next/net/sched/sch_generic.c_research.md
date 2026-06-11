# Research: sources/bpf-next/net/sched/sch_generic.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_generic.c`
Purpose: core qdisc infrastructure for allocation, lifecycle, dequeue/transmit orchestration, default qdisc attachment, watchdog handling, and shared helpers used by most schedulers.

- Important exported/global symbols include `default_qdisc_ops`, `noop_qdisc`, `pfifo_fast_ops`, `sch_default_prio2band`, `qdisc_alloc()`, `qdisc_create_dflt()`, `qdisc_reset()`, `qdisc_put()`, `dev_activate()`, `dev_deactivate()`, `psched_ratecfg_precompute()`, and mini-qdisc pair helpers.
- The dequeue/transmit engine centers on `dequeue_skb()`, `qdisc_restart()`, `__qdisc_run()`, and `sch_direct_xmit()`. It handles `gso_skb` requeues, bad-txq skbs, bulk dequeue, xmit validation, queue-frozen states, and requeue on `NETDEV_TX_BUSY`.
- Device integration code attaches default qdiscs, transitions active vs sleeping qdiscs, freezes/unfreezes TX queues, runs the watchdog, and manages lifecycle across interface up/down and queue-count changes.
- This file also defines built-in qdiscs: `noop`, `noqueue`, and `pfifo_fast`. `pfifo_fast` uses three `skb_array` rings keyed by `sch_default_prio2band`.
- Memory/lifecycle rules matter: qdisc objects carry refcounts, may have per-CPU stats allocations, are RCU-freed, and can be built-in vs dynamically destroyed. Many other files in this subset depend on `qdisc_create_dflt(&pfifo_qdisc_ops, ...)`, `qdisc_hash_add()`, `qdisc_watchdog_*`, and stats helpers defined here or nearby.
- Risks: concurrency is the main complexity. There are multiple locks/state bits (`qdisc_lock`, device TX lock, `__QDISC_STATE_*`, per-CPU/no-lock modes) and careful barriers. Bugs here affect every scheduler, especially around requeue, deactivate, and busy queue handling.
- Study notes: treat this as the substrate for the rest of the subset. Reading `qdisc_alloc/create/reset/put`, then `dequeue_skb` -> `sch_direct_xmit`, gives the most leverage.
