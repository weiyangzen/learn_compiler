# Research: sources/bpf-next/net/sched/sch_dualpi2.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_dualpi2.c`
- Purpose: modern dual-queue AQM for L4S/Prague-style traffic, combining a classic queue and low-latency queue with PI2 probability control, optional step marking, starvation protection, ECN-based classification, and optional early drop or GSO splitting.
- Important symbols/config: `dualpi2_sched_data` holds both queues, PI2 parameters (`pi2_target`, `pi2_tupdate`, `pi2_prob`, `pi2_alpha`, `pi2_beta`), step-threshold state, coupling/ECT/classification settings, memory limit, and stats. `dualpi2_qdisc_enqueue()` classifies via `dualpi2_skb_classify()`, optionally segments GSO, and stores enqueue timestamps in `dualpi2_skb_cb`; `dualpi2_qdisc_dequeue()` chooses between classic/L4S via WRR-like credit protection, then applies `must_drop()` and step AQM; `dualpi2_timer()` periodically recomputes marking probability with `calculate_probability()`.
- Dependencies: qdisc core, hrtimer, ECN helpers, classifier blocks, packet timestamping via skb cb, and tc ABI attrs `TCA_DUALPI2_*`. The L queue is an internal child `pfifo_qdisc`.
- Integration role: classful mainly for external filter attachment (`tcf_block`) and walk support; runtime behavior is mostly in its own dual-queue scheduler rather than generic class hierarchy.
- Risks: new 2024 code with more novel ABI and behavior. Sensitive points are alpha/beta scaling and overflow bounds, dual accounting between parent queue and internal L queue, deferred-drop backlog fixes, overload behavior differences (`drop_overload`), and enqueue/dequeue asymmetry when L-queue packets are counted in both queues.
- Study notes: study three layers separately: classification (`ecn_mask`, skb priority, tc filters), PI2 controller update loop, and dequeue arbitration (`c_protection_credit` plus step AQM).
