# Research: sources/bpf-next/net/sched/act_ctinfo.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_ctinfo.c`
- Purpose: extracts selected conntrack mark bits into packet DSCP and/or copies conntrack mark bits into `skb->mark`.
- Important symbols: `tcf_ctinfo_act()`; helpers `tcf_ctinfo_dscp_set()` and `tcf_ctinfo_cpmark_set()`; validation in `tcf_ctinfo_init()` enforces DSCP-mask shape and state-mask non-overlap.
- Dependencies/configuration: conntrack lookup APIs, IPv4/IPv6 DSCP helpers, tc action framework, per-action atomic64 counters for DSCP/cpmark statistics.
- Integration role: lets tc restore QoS or mark state from conntrack metadata without running the heavier `ct` action.
- Risks: DSCP mode requires a contiguous 6-bit mask; writable-header failures are counted separately; fallback conntrack lookup is needed when skb has no cached ct state; semantics depend on configured mode bits.
- Study notes: this action is a targeted metadata transformer, not a general conntrack operator.
