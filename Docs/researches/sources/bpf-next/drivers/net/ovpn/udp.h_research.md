# Research: sources/bpf-next/drivers/net/ovpn/udp.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/udp.h`
**Purpose:** public UDP transport attach/detach and send API. **Important symbols/config:** `ovpn_udp_socket_attach()`, `ovpn_udp_socket_detach()`, `ovpn_udp_send_skb()`. **Dependencies/integration:** called from socket setup and datapath TX. **Risks/study notes:** small header; all policy and route/cache behavior live in `udp.c`.
