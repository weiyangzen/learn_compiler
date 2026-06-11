# Research: sources/bpf-next/net/ipv4/datagram.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ipv4/datagram.c`
- Purpose: shared IPv4 datagram connect and route-cache maintenance helpers used by UDP/RAW-style sockets.
- Important symbols: `__ip4_datagram_connect()` resolves destination route, validates broadcast permission, updates bound/local/peer addresses and ports, sets `TCP_ESTABLISHED` for connected datagram semantics, seeds tx hash and `inet_id`, and installs `sk_dst`; `ip4_datagram_connect()` is the locked wrapper; `ip4_datagram_release_cb()` refreshes an obsolete cached route without assuming the send path holds the socket lock.
- Dependencies: IPv4 routing (`ip_route_connect`, `ip_route_output_flow`), multicast address selection, `reuseport_has_conns_set()`, socket destination cache, and inet socket state fields.
- Integration role: provides common connect logic reused below transport-specific send/receive implementations instead of duplicating route/address setup in each datagram protocol.
- Risks: datagram sockets are marked `TCP_ESTABLISHED` once connected, which is normal in kernel internals but easy to misread; multicast uses `mc_index`/`mc_addr` overrides; release callback must use `sk_dst_set()` because UDP transmit can race on `sk_dst_cache`.
- Study notes: pair this with `inet_dgram_connect()` in `af_inet.c` to see where generic PF_INET logic hands off to IPv4-specific route/address binding.
