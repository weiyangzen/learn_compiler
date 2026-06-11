# Research: sources/bpf-next/drivers/net/ovpn/udp.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/udp.c`
**Purpose:** UDP tunnel transport handling for receive decapsulation, peer lookup, routed output, and socket encapsulation attachment. **Important symbols/config:** `ovpn_udp_encap_recv()` filters `DATA_V2`, falls back to userspace for unknown/control traffic, and resolves peer by ID or transport address; `ovpn_udp4_output()/ovpn_udp6_output()` use `dst_cache` and route lookup; `ovpn_udp_socket_attach/detach()` install/remove UDP tunnel callbacks. **Dependencies/integration:** relies on `udp_tunnel`, routing APIs, bind state, `ovpn_recv()`, and peer teardown on socket destroy. **Risks/study notes:** cached local source addresses are invalidated when route/source becomes unusable; IPv6 transmit forces fragmentation via `skb->ignore_df = 1`; receive drops V1 outright.
