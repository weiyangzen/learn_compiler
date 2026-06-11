# Research: sources/bpf-next/net/ipv6/inet6_connection_sock.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/inet6_connection_sock.c`
- Purpose: IPv6 routing and transmit helpers for connection-oriented sockets, mainly request sockets and established `inet_connection_sock` users.
- Important symbols: `inet6_csk_route_req()`, `inet6_csk_route_socket()`, `inet6_csk_xmit()`. These populate `flowi6`, run `fl6_update_dst()` against IPv6 tx options, resolve routes with `ip6_dst_lookup_flow()`, and cache/store dst entries.
- Dependencies/config: depends on IPv6 socket state (`ipv6_pinfo`), request socket state (`inet_request_sock`), security classifiers, ECN helpers, and `ip6_xmit()`.
- Integration role: common lower-layer utility used by TCPv6-style protocols to route SYN-ACK/request traffic and send data while reusing cached dst state via `__sk_dst_check()`/`np->dst_cookie`.
- Risks: soft errors are only recorded on route failure in `inet6_csk_xmit()`; caller must respect returned `NULL`/`ERR_PTR`; `fl6->daddr` is temporarily rewritten during route resolution and explicitly restored.
- Study notes: this file is very small but sits on the hot path; most policy and routing semantics live in shared IPv6 routing helpers rather than here.
