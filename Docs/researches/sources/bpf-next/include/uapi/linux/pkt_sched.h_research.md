# Research: sources/bpf-next/include/uapi/linux/pkt_sched.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/pkt_sched.h`
- Purpose/integration: companion UAPI for traffic schedulers/qdiscs, exposing common handle math, rate/size descriptions, qdisc option structs, stats structs, and per-qdisc netlink attribute enums.
- Key symbols/deps: depends on `linux/const.h` and `linux/types.h`; defines handle macros (`TC_H_*`), `tc_stats`, `tc_ratespec`, and a large set of qdisc configs/stats such as `tc_tbf_qopt`, `tc_red_qopt`, `tc_netem_qopt`, `tc_mqprio_qopt`, `tc_codel_xstats`, `tc_fq_qd_stats`, `tc_etf_qopt`, and TAPRIO/CAKE/DUALPI2 attribute spaces.
- Risks/study notes: many structs embed timing/rate units in comments rather than types, so callers must honor units exactly; newer ioctls/netlink attributes often coexist with v1 layouts and valid-flag masks; ABI stability depends on preserving enum order, struct sizes, and reserved fields.
