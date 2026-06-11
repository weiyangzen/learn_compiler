# Research: sources/bpf-next/net/sched/act_ct.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_ct.c`
- Purpose: full tc connection-tracking action, including zone selection, NAT, helper assignment, mark/label updates, commit/clear semantics, and hardware-offload flow-table integration.
- Important symbols: `tcf_ct_act()` is the main datapath; `struct tcf_ct_params` is populated by `tcf_ct_fill_params()` and NAT helper `tcf_ct_fill_params_nat()`; per-zone offload tables are managed through `struct tcf_ct_flow_table`, `zones_ht`, and `act_ct_wq`; offload callbacks are implemented by `tcf_ct_offload_act_setup()`.
- Dependencies/configuration: deep netfilter stack (`nf_conntrack`, NAT, helpers, labels, seqadj, flow table, defrag), tc action core, ingress/clsact attachment requirements, and static branch `tcf_frag_xmit_count`.
- Integration role: this is the bridge between tc classification/action pipelines and conntrack state, both in software and in hardware offload-capable flow tables.
- Risks: behavior is highly stateful; fragment handling, cached `skb->_nfct`, helper assignment, NAT commit, and flow-table promotion all interact; offload support is protocol- and state-dependent; binding is explicitly rejected outside ingress/clsact.
- Study notes: there are effectively two engines here: the immediate tc packet path and the per-zone `nf_flowtable` acceleration path. Read both to understand observed behavior.
