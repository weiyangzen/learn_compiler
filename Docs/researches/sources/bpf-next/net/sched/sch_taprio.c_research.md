# Research: sources/bpf-next/net/sched/sch_taprio.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sched/sch_taprio.c`
Purpose: implements `taprio`, a time-aware priority scheduler for TSN/802.1Qbv-style gate control lists, with software scheduling, txtime-assist, and full hardware offload modes.

Important symbols/configuration:
- `struct sched_entry` models one gate control list entry: `gate_mask`, `interval`, per-TC `gate_duration`, budgets, close times, and next txtime.
- `struct sched_gate_list` holds an entire schedule: entries list, `base_time`, `cycle_time`, `cycle_time_extension`, per-TC `max_open_gate_duration/max_sdu/max_frm_len`.
- `struct taprio_sched` tracks child qdiscs per TXQ, current/admin/oper schedules, hrtimer state, offload flags, per-TC queue mapping, and link-speed-derived `picos_per_byte`.
- `taprio_change()` is the main control path: parse netlink config, optionally update mqprio mapping, build new admin schedule, validate clock/flags/TC entries, compute SDU limits, enable/disable offload, and activate/admin-swap schedules.
- Dequeue path splits by environment: `taprio_dequeue_tc_priority()` for correct mqprio behavior, `taprio_dequeue_txq_priority()` for broken drivers; `advance_sched()` rotates schedule entries on hrtimer expiration.

Dependencies:
- qdisc core, mqprio helper library, ethtool capabilities, netdevice TC setup/offload API, hrtimers, RCU, GSO segmentation, TCP timestamp fields, netlink policy parsing.

Integration role:
- Root-only qdisc for multiqueue devices; can either sit above per-TXQ child qdiscs in software or configure hardware offload through `ndo_setup_tc(TC_SETUP_QDISC_TAPRIO, ...)`.
- Also registers a netdevice notifier to recompute timing-derived queue SDU limits on link changes.

Risks:
- Concurrency is nontrivial: schedule pointers are RCU-protected, current entry updates use `current_entry_lock`, enqueue/dequeue and admin/oper swaps interact with timers.
- Correctness depends on consistent clock domain handling (`clockid`, `tk_offset`, PHC assumptions in full offload).
- Size-table absence reduces accuracy of dynamic frame-length limits; code emits extack warning only.
- Broken mqprio handling is driver-capability sensitive and changes dequeue semantics materially.

Study notes:
- Read in this order: data structures, `parse_taprio_schedule()`, `advance_sched()`, `get_packet_txtime()`, then enqueue/dequeue.
- Distinguish the three modes clearly:
  - software gating: hrtimer-driven dequeue enforcement
  - txtime-assist: software computes `skb->tstamp`
  - full offload: driver owns schedule execution
