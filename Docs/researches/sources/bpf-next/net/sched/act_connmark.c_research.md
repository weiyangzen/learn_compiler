# Research: sources/bpf-next/net/sched/act_connmark.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_connmark.c`
- Purpose: tc action that copies a conntrack mark into `skb->mark`.
- Important symbols: `tcf_connmark_act()`; params struct `tcf_connmark_parms` with `net`, `zone`, and `action`; `tcf_connmark_init()`/`tcf_connmark_dump()`/`tcf_connmark_cleanup()`.
- Dependencies/configuration: netfilter conntrack tuple lookup (`nf_ct_get`, `nf_ct_get_tuplepr`, `nf_conntrack_find_get`, zones), tc action framework, IPv4/IPv6 header availability.
- Integration role: allows tc rules to restore or reuse conntrack marking during packet classification/action processing.
- Risks: only meaningful for IPv4/IPv6 packets; ingress may require explicit lookup if skb has no cached conntrack; this action uses “overlimits” stats as a count of successful mark copies, which is non-obvious.
- Study notes: compare with `act_ctinfo.c`; `connmark` copies the whole mark, whereas `ctinfo` can selectively map mark bits into DSCP or skb mark.
