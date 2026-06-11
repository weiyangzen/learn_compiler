# Research: sources/bpf-next/net/sched/sch_mqprio.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_mqprio.c`
- Purpose: implements `mqprio`, a classful multiqueue priority scheduler that maps priorities to traffic classes and queues, optionally offloaded to hardware.
- Important symbols/config: `struct mqprio_sched`, `mqprio_enable_offload()`, `mqprio_parse_opt()`, `mqprio_parse_nlattr()`, `mqprio_parse_tc_entries()`, `mqprio_dump()`.
- Core flow: `mqprio_init()` validates root/multiqueue constraints, parses `struct tc_mqprio_qopt` plus optional nested attrs, allocates one child qdisc per TX queue, then either programs hardware via `ndo_setup_tc(..., TC_SETUP_QDISC_MQPRIO, ...)` or sets software `num_tc`/queue maps.
- Important configuration: optional attrs `TCA_MQPRIO_MODE`, `TCA_MQPRIO_SHAPER`, per-TC min/max rates, and `TCA_MQPRIO_TC_ENTRY` frame-preemption flags; preemption requires `ethtool_dev_mm_supported(dev)`.
- Dependencies: shared helpers in `sch_mqprio_lib.*`, netdevice TC mapping APIs, ethtool MM capability query, and offload contract `struct tc_mqprio_qopt_offload`.
- Integration role: qdisc id `"mqprio"` exposes two logical class regions: queue-backed classes `1..num_tx_queues` and virtual traffic-class nodes starting at `TC_H_MIN_PRIORITY`.
- Risks: nested netlink attrs are accepted only in hardware mode; min/max rate attrs are valid only with `TC_MQPRIO_SHAPER_BW_RATE`; dump-class and dump-stats logic must distinguish per-queue versus per-TC virtual classes.
- Study notes: focus on the separation between queue topology and traffic-class topology; `mqprio_dump_class_stats()` is the clearest place to see both models.
