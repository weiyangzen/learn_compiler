# Research: sources/bpf-next/net/ipv4/inetpeer.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inetpeer.c`
- Purpose: long-lived peer cache keyed by address, storing per-peer metrics and rate-limit state independently of routes.
- Important symbols: `inet_peer_base_init()` initializes the RB-tree container; `inet_initpeers()` sizes the global threshold from RAM; `inet_getpeer()` performs a seqlock-assisted lockless lookup with fallback to write-locked insertion and opportunistic GC.
- GC policy: `inet_peer_gc()` removes zero-ref peers based on adaptive TTL between `inet_peer_minttl` and `inet_peer_maxttl`, with more aggressive pruning once `inet_peer_threshold` is reached.
- Dependencies and integration: used by IPv4 code that wants stable peer state such as fragment-distance tracking and ICMP rate limiting; uses `secure_seq` headers, RB trees, seqlocks, refcounts, and RCU freeing.
- Risks: lookup can race writers and must retry via `read_seqretry`; GC uses `refcount_dec_if_one()` so only unshared entries are reclaimed; TTL/load heuristics are global tunables rather than protocol-local policy.
- Study notes: `inet_peer_xrlim_allow()` is a generic token-bucket limiter stored on the peer object, not a route object, so different subsystems can implicitly share suppression state.
