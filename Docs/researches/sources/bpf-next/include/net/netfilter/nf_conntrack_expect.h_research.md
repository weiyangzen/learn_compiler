# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_expect.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_expect.h`
Purpose: definitions and APIs for conntrack expectations (anticipated related flows). Important symbols are `struct nf_conntrack_expect`, expectation-policy constants, lookup/unlink/remove/iterate/allocation/init/related-report APIs, and zone helpers. Dependencies are refcounting, timers, conntrack core/zones, and optional NAT state; integration role is the mechanism helpers use to admit related connections such as data channels. Risks/study notes: expectations are network-namespace scoped and RCU/finalizer managed; `NF_CT_EXP_F_SKIP_MASTER` changes matching semantics and is easy to overlook.
