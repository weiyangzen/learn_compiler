# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_sh.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_sh.c`
Implements source hashing (`sh`) with a fixed bucket table mapping source IP, optionally source port, to backends. Important pieces are `ip_vs_sh_state`, `ip_vs_sh_hashkey`, direct vs fallback lookup (`ip_vs_sh_get`, `ip_vs_sh_get_fallback`), full table reassignment on service changes, and port extraction controlled by service flags `IP_VS_SVC_F_SCHED_SH_PORT` and `IP_VS_SVC_F_SCHED_SH_FALLBACK`. Dependencies are on destination order/weights, RCU-held bucket pointers, and skb header parsing. Risks include simplistic weighted assignment during `ip_vs_sh_reassign` rather than consistent hashing, full-table rebuild on every dest change, and poor behavior if many buckets map to currently unavailable backends without fallback enabled.
