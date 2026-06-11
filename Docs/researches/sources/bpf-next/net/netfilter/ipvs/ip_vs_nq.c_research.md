# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_nq.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_nq.c`
Implements `nq` (“never queue”), a two-speed scheduler: immediately pick an idle server if one exists, otherwise choose the backend minimizing `(activeconns + 1) / weight`. The notable helper is `ip_vs_nq_dest_overhead`; the scheduler is otherwise a weighted scan over destinations using the same integer cross-multiplication pattern seen in SED/WLC. Dependencies are only IPVS destination counters and flags. Risk profile is low, but it ignores inactive connections and therefore is tuned to active-connection latency rather than total occupancy.
