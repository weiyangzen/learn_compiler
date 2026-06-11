# Research: sources/bpf-next/drivers/net/ovpn/tcp.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/ovpn/tcp.c`
**Purpose:** TCP transport adaptation layer that frames OpenVPN packets with a 16-bit length header, intercepts socket callbacks, routes `DATA_V2` to kernel and non-data/control traffic to userspace. **Important symbols/config:** `ovpn_tcp_parse()/ovpn_tcp_rcv()` integrate `strparser`; `ovpn_tcp_recvmsg/sendmsg/poll/close/release` replace socket proto/ops behavior; `ovpn_tcp_send_skb()` queues or writes framed packets; `ovpn_tcp_socket_attach/detach()` swap callbacks and protocol tables. **Dependencies/integration:** depends on `peer->tcp` substate, `sock->sk_user_data`, `strparser`, and deferred peer deletion work. **Risks/study notes:** callback hijacking is invasive and must restore original `sk_prot`/`ops`; send path carefully handles `sock_owned_by_user()` and backlog; transport errors trigger peer teardown because stream recovery is not attempted.
