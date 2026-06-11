# Research: sources/bpf-next/net/sched/sch_htb.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_htb.c`
- Purpose: implements the classful `htb` qdisc, a hierarchical token bucket scheduler with borrowing, DRR-style leaf service, event-driven token/mode transitions, and optional hardware offload.
- Important symbols/config: `struct htb_sched`, `struct htb_class`, `struct htb_level`, `enum htb_cmode`; module params `htb_hysteresis` and `htb_rate_est`; protocol/version guard via `HTB_VER` vs `TC_HTB_PROTOVER`.
- Core flow: `htb_classify()` picks a leaf or direct queue; `htb_enqueue()` sends packets to leaf qdiscs or `direct_queue`; `htb_dequeue()` runs pending events, then walks levels/priorities and calls `htb_dequeue_tree()`; token accounting happens in `htb_charge_class()`.
- Data structures/dependencies: heavy use of RB trees for wait queues and per-priority row/feed trees; class hash via `qdisc_class_hash`; filters via `tcf_proto`/`tcf_block`; timing via `qdisc_watchdog`, `ktime_get_ns()`, and workqueue fallback; offload via `ndo_setup_tc(..., TC_SETUP_QDISC_HTB, ...)`.
- Integration role: exported as qdisc id `"htb"` with full class ops (`change`, `delete`, `graft`, stats dump, filter binding); supports software-only trees and root-only offload mode with per-TX-queue direct qdiscs.
- Risks: complex invariants between `prio_activity`, `cmode`, feed/row membership, and `pq_node`; parent leaf-to-inner and inner-to-leaf transitions are delicate; offload and software paths diverge significantly; `too many events` path shows scheduler pressure can defer work.
- Study notes: start with `htb_change_class()` for object lifecycle, then trace `htb_activate_prios()`/`htb_deactivate_prios()`, then `htb_dequeue()` plus `htb_do_events()` to understand runtime scheduling.
