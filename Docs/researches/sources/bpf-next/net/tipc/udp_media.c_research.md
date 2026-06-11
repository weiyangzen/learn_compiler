# Research: sources/bpf-next/net/tipc/udp_media.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/udp_media.c`
Implements the UDP bearer backend for TIPC: translating media addresses, creating/binding UDP tunnel sockets, sending unicast/multicast/replicast traffic, learning remote peers, receiving encapsulated TIPC frames, and exporting bearer configuration via netlink. Core objects are `udp_media_addr`, `udp_replicast`, and `udp_bearer`, with key entry points `tipc_udp_enable()`, `tipc_udp_disable()`, `tipc_udp_send_msg()`, and netlink helpers.

Dependencies include UDP tunnel infrastructure, IPv4/IPv6 routing and multicast APIs, TIPC bearer/media abstractions, and TIPC receive dispatch. Risks/study areas are address-family branching, multicast vs replicast behavior, route/dst cache lifetime, RCU cleanup of replicast peers, node-ID autoconfiguration from local IPv6 bytes, and the receive path’s reliance on `sk_user_data` plus `synchronize_net()` during teardown.
