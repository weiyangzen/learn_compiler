# Research: sources/bpf-next/include/net/tc_act/tc_ct.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_ct.h`
Purpose: tc conntrack/NAT action state, with optional flowtable integration when `CONFIG_NF_CONNTRACK` is enabled. Important symbols: `struct tcf_ct_params`, `zone`, `mark`, `labels`, `range`, `ct_action`, `nf_ft`, `to_ct()`, `to_ct_params()`, and `tcf_ct_flow_table_restore_skb()`. Dependencies/integration: pulls in netfilter conntrack/NAT/labels and uses tc action locks for protected dereference; the non-conntrack build provides stubs. Risks/study notes: this header exposes multiple config gates (`CONFIG_NF_CONNTRACK`, `CONFIG_NET_ACT_CT`), and mixed locking styles matter: some helpers require `a->tcfa_lock`, others assume feature absence.
