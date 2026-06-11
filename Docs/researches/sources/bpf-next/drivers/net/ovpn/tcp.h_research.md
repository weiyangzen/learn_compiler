# Research: sources/bpf-next/drivers/net/ovpn/tcp.h

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/tcp.h`
**Purpose:** public TCP transport hooks and init entry point. **Important symbols/config:** `ovpn_tcp_init()`, socket attach/detach/wait helpers, and `ovpn_tcp_send_skb()/ovpn_tcp_tx_work()`. **Dependencies/integration:** used by `socket.c` and TX paths. **Risks/study notes:** comments clarify that OpenVPN-over-TCP prepends payload length, which is central to parser symmetry.
