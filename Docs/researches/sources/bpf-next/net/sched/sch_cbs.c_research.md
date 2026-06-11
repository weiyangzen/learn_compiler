# Research: sources/bpf-next/net/sched/sch_cbs.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_cbs.c`
- Purpose: Credit Based Shaper for TSN traffic, implementing IEEE 802.1Q CBS either in software or via driver offload.
- Important symbols/config: `cbs_sched_data` stores credits, slopes, credit bounds, target child qdisc, and offload mode. `cbs_enqueue_soft()` and `cbs_dequeue_soft()` implement credit accrual/depletion timing; `cbs_enable_offload()`/`cbs_disable_offload()` hand configuration to `ndo_setup_tc(TC_SETUP_QDISC_CBS)`; `cbs_policy[]` accepts `TCA_CBS_PARMS` (`struct tc_cbs_qopt`).
- Dependencies: wraps a child FIFO qdisc created by `qdisc_create_dflt()`, uses watchdog timing, ethtool link settings to derive `port_rate`, and a netdevice notifier to refresh rate on `NETDEV_UP/CHANGE`.
- Integration role: classful wrapper with exactly one child class/qdisc. Parent backlog/stats are maintained separately from the child, and configuration can switch between software scheduling and hardware offload.
- Risks: software timing depends on link speed estimation and timestamp arithmetic; offload/software transitions must keep behavior coherent; notifier lookup uses global `cbs_list`; only one matching qdisc is updated on notifier scan because loop breaks on first match.
- Study notes: focus on credit math helpers (`timediff_to_credits`, `delay_from_credits`, `credits_from_len`) and how parent/child qdisc accounting is mirrored.
