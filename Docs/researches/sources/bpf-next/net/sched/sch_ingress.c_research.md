# Research: sources/bpf-next/net/sched/sch_ingress.c

Source group: `group-004134-c5ec873824f5`
Grouped report: `Docs/researches/groups/group-004134-c5ec873824f5_research.md`

## `sources/bpf-next/net/sched/sch_ingress.c`
- Purpose: implements the filter-only `ingress` and `clsact` qdiscs; these are attachment points for classifier/action chains, not packet queues.
- Important symbols/config: `struct ingress_sched_data`, `struct clsact_sched_data`, `mini_Qdisc_pair`, `tcf_block_ext_info`; valid parents are strictly `TC_H_INGRESS` and `TC_H_CLSACT`.
- Core flow: `ingress_init()` and `clsact_init()` create/fetch TCX miniq entries, initialize `mini_Qdisc_pair`, and bind ingress/egress `tcf_block`s with binder types `FLOW_BLOCK_BINDER_TYPE_CLSACT_*`; destroy paths reverse this and drop ingress/egress queue accounting.
- Dependencies: `tcf_block_get_ext()`/`put_ext()`, `net/tcx.h` (`tcx_entry_fetch_or_create`, `tcx_miniq_inc/dec`, `tcx_entry_update/free`), RTNL dereference helpers, and chain-head callback `clsact_chain_head_change()`.
- Integration role: qdisc ids `"ingress"` and `"clsact"` expose block getters/setters for ingress and egress control planes, so BPF/tc classifiers can hook before normal egress qdiscs.
- Risks: behavior depends on correct parent handle and TCX entry lifetime; there is no queueing fallback; class operations are mostly placeholders, so callers must treat these as block anchors rather than schedulers.
- Study notes: compare `ingress_*` and `clsact_*` side by side; the main distinction is one ingress-only block versus dual ingress/egress block state.
