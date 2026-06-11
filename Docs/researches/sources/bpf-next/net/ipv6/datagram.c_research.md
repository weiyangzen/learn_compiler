# Research: sources/bpf-next/net/ipv6/datagram.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/datagram.c`
- Purpose: shared IPv6 datagram helpers for UDP/RAW-style sockets: connect, cached dst refresh, ancillary data send/receive, and error-queue handling.
- Important symbols: `ip6_datagram_flow_key_init()` builds `flowi6`; `ip6_datagram_dst_update()` refreshes route cache and optionally fixes bound source addresses; `__ip6_datagram_connect()` handles IPv6 and v4-mapped connect logic; `ipv6_recv_error()` / `ipv6_recv_rxpmtu()` expose error and PMTU queues; `ip6_datagram_send_ctl()` parses IPv6 cmsgs.
- Dependencies: IPv6 routing and flowlabel logic, tx option handling, IPv4-mapped compatibility paths, reuseport rehashing, error queue infrastructure, ancillary control-message parsers, capability checks for raw extension-header injection.
- Integration role: central library code reused by IPv6 datagram protocols for route setup, socket state transitions, PMTU/error reporting, and per-send control message overrides.
- Risks: control-message parsing mixes modern and RFC2292 legacy APIs; route and source-address updates must keep IPv4-mapped and IPv6 socket fields coherent; extension-header cmsgs are privilege-gated and structurally validated but still easy to misuse.
- Study notes: trace `__ip6_datagram_connect()`’s rollback path on route failure, and inspect `ip6_datagram_recv_specific_ctl()` to see how incoming extension headers are reparsed into cmsgs in wire order.
