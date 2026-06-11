# Research: sources/bpf-next/net/sched/sch_ets.c

Source group: `group-004133-5ad1857e2094`
Grouped report: `Docs/researches/groups/group-004133-5ad1857e2094_research.md`

## `sources/bpf-next/net/sched/sch_ets.c`
Purpose: implements the `ets` qdisc, a classful scheduler combining strict-priority bands and DRR-style bandwidth-sharing bands to match 802.1Qaz Enhanced Transmission Selection semantics.

- Key state is split between `struct ets_sched` and fixed-size `classes[TCQ_ETS_MAX_BANDS]`; `nstrict` partitions strict bands from deficit-based bands, `prio2band[]` maps skb priorities, and `active` holds currently backlogged DRR classes.
- Enqueue path is `ets_classify()` -> child `qdisc_enqueue()`. Classification first honors attached tc filters (`filter_list`/`block`), then falls back to `prio2band`. Dequeue first scans strict bands in order, then round-robins the `active` list using `quantum`/`deficit`.
- Netlink configuration is validated through `ets_policy`, `ets_qdisc_priomap_parse()`, and `ets_qdisc_quanta_parse()`. `ets_qdisc_change()` is the main reconfiguration path and also allocates default child `pfifo` qdiscs for newly added bands.
- Hardware integration is explicit: `ets_offload_change()`, `ets_offload_graft()`, `ets_offload_dump()`, and `ets_offload_destroy()` translate software state into `tc_ets_qopt_offload` for `ndo_setup_tc(TC_SETUP_QDISC_ETS, ...)`.
- Risks: band resizing is subtle because active-list membership, child qdisc lifetime, and offload state all change together; strict/non-strict transitions must preserve list invariants. `ets_class_qlen_notify()` relies on the parent qdisc’s `qlen` semantics and could be worth double-checking during offload or head-drop scenarios.
- Study notes: compare with `sch_prio` for strict-band behavior and `sch_drr` for deficit handling; the file is a good example of a “classful but not freely class-creatable” qdisc API.
