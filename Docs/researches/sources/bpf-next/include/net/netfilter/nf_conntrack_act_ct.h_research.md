# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_act_ct.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_act_ct.h`
Purpose: conntrack extension used by TC `act_ct` to record interface indices. Important symbols are `struct nf_conn_act_ct_ext`, lookup/add/fill helpers, and `CONFIG_NET_ACT_CT` stubs. Dependencies are conntrack core/common/extension headers; integration role is metadata propagation from skb/device into conntrack for TC action use. Study note: filling only occurs in `init_net`, which is a visible policy choice in this header.
