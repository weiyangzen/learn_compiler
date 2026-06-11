# Research: sources/bpf-next/net/sched/sch_api.c

Source group: `group-004132-75ee23f11404`
Grouped report: `Docs/researches/groups/group-004132-75ee23f11404_research.md`

## `sources/bpf-next/net/sched/sch_api.c`
- Purpose: core traffic-control/qdisc control plane for Linux `net/sched`; registers qdisc modules, creates/changes/grafts qdiscs and classes, manages shared rate/size tables, emits rtnetlink notifications, and wires RTM `{NEW,DEL,GET}{QDISC,TCLASS}` handlers.
- Important symbols: `register_qdisc()`/`unregister_qdisc()` maintain the global `qdisc_base` list under `qdisc_mod_lock`; `qdisc_create()`, `qdisc_change()`, `qdisc_graft()` implement lifecycle and parent-child attachment; `qdisc_lookup*()` and `qdisc_hash_add/del()` resolve handles; `qdisc_get_rtab()/put_rtab()` and `qdisc_get_stab()/put_stab()` deduplicate shaping metadata; `qdisc_watchdog_*()` wraps hrtimer-based wakeups; `qdisc_class_hash_*()` supports classful qdisc class lookup.
- Netlink/config surface: `rtm_tca_policy[]` defines accepted attrs such as `TCA_KIND`, `TCA_RATE`, `TCA_STAB`, ingress/egress block indices, and dump-invisible flag. The file validates many ABI-visible error cases through `extack` strings, so user-visible semantics are largely defined here.
- Dependencies: relies on rtnetlink, `net_device`/queue APIs, classifier APIs (`pkt_cls.h`, `tcf_block`, class walkers), stats helpers (`gnet_stats_*`), module autoloading (`request_module`), BPF-aware module refcount helpers (`bpf_try_module_get`, `bpf_module_put`), and qdisc ops provided by individual schedulers.
- Integration role: every concrete qdisc in this group plugs into this API via `struct Qdisc_ops`; this file is the dispatcher between userland `tc`, kernel object graphs, and driver offload callbacks (`ndo_setup_tc`, `TC_SETUP_*`, `TC_QUERY_CAPS`).
- Risks: heavy locking/RCU interplay around qdisc lookup/graft/offload is easy to regress; handle/parent loop validation is subtle; changing notification or extack behavior affects userspace ABI; shared table refcounting is manual; root ingress graft path has special lifetime rules around filter requests and miniq pointers.
- Study notes: trace `tc_modify_qdisc()` -> `__tc_modify_qdisc()` -> `qdisc_create()`/`qdisc_graft()` for qdisc lifecycle, and `tc_ctl_tclass()` -> `__tc_ctl_tclass()` for class lifecycle. Also note built-in qdisc registration in `pktsched_init()` and how `psched` proc/net exposure is per-netns.
