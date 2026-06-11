# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_mh.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_mh.c`
Implements Maglev hashing (`mh`) using a prime-sized lookup table (`primes[]`, `IP_VS_MH_TAB_SIZE`) populated from per-destination permutation parameters (`offset`, `skip`, `turns`). Key paths are hash generation (`ip_vs_mh_hashkey` with siphash seeds), table rebuild on service init or destination change (`ip_vs_mh_reassign`, `ip_vs_mh_permutate`, `ip_vs_mh_populate`), and runtime lookup with optional fallback and source-port inclusion controlled by service flags `IP_VS_SVC_F_SCHED_MH_FALLBACK` and `IP_VS_SVC_F_SCHED_MH_PORT`. It depends on IPVS dest weights/last_weight, RCU-held lookup slots, bitmap allocation, gcd/bit-shift normalization, and skb transport-port extraction. Risks include full-table rebuild cost on every dest update, deterministic but non-random fixed hash secrets in this file, and fallback behavior scanning the table when selected backends are unavailable.
