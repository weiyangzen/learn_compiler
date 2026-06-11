# Research: sources/bpf-next/drivers/net/wireguard/ratelimiter.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/ratelimiter.c`
Purpose: handshake source-IP token-bucket ratelimiter with GC and global refcounted init. Important symbols: `wg_ratelimiter_allow`, `wg_ratelimiter_init/uninit`, `ratelimiter_entry`, `gc_work`, `PACKETS_PER_SECOND`, `PACKETS_BURSTABLE`.
Dependencies/integration: consulted by cookie/handshake receive path to resist abuse; uses IPv4 and optional IPv6 hash tables keyed by address plus `struct net *`. Risks/study notes: state is global across devices, not per-device; entries are RCU-freed and GC’d once per second; capacity is RAM-derived and exceeded allocation fails closed.
