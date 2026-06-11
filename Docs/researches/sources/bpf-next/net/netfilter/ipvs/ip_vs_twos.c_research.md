# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_twos.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_twos.c`
Implements `twos`, the “power of two choices” scheduler: pick two weighted-random destinations and select the one with lower connection overhead normalized by weight. Important logic is total-weight accumulation, two calls to `get_random_u32_below`, weighted selection by decrementing `rweight1/rweight2`, and final comparison using `ip_vs_dest_conn_overhead`. Dependencies are on IPVS weights/overload flags and kernel RNG. Risks are low but worth noting: selection is O(n) per request and uses instantaneous counters only, so fairness depends on destination list stability and accurate weights.
