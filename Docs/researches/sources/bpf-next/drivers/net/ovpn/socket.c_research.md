# Research: sources/bpf-next/drivers/net/ovpn/socket.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/socket.c`
**Purpose:** wraps kernel sockets in `ovpn_socket`, attaches protocol-specific hooks, manages shared UDP vs exclusive TCP ownership, and handles release. **Important symbols/config:** `ovpn_socket_new()` validates socket reuse rules and increments either peer or netdev refs; `ovpn_socket_release()` clears `peer->sock`, drops krefs under `lock_sock()`, waits for RCU readers, then performs protocol-specific final cleanup. **Dependencies/integration:** dispatches to `ovpn_udp_socket_attach/detach` and `ovpn_tcp_socket_attach/detach`; interacts with peer lifecycle and `sock_hold/put`. **Risks/study notes:** reuse semantics differ sharply between UDP and TCP; release path may sleep and assumes a single logical release per peer.
