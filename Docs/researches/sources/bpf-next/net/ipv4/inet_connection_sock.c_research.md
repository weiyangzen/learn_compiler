# Research: sources/bpf-next/net/ipv4/inet_connection_sock.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/inet_connection_sock.c`
- Purpose: shared connection-oriented INET socket support for bind/ephemeral port allocation, listen/accept queues, request socket lifecycle, child socket setup, timers, and route setup for request/accepted sockets.
- Important symbols: `inet_rcv_saddr_equal()` and helpers implement dual-stack wildcard/address matching; `inet_sk_get_local_port_range()` merges netns ephemeral range with per-socket `IP_LOCAL_PORT_RANGE`; `inet_csk_find_open_port()` and `inet_csk_get_port()` drive odd-port biased autobind and bind bucket creation; `inet_csk_accept()` / `inet_csk_wait_for_connect()` manage accept queue dequeueing.
- Request-socket path: `inet_reqsk_alloc()`, `inet_reqsk_clone()`, `reqsk_timer_handler()`, `inet_csk_reqsk_queue_hash_add()`, `inet_csk_complete_hashdance()`, and `inet_csk_listen_stop()` handle SYN-RECV request allocation, retransmit timeout, reuseport migration, accept-queue insertion, and shutdown cleanup.
- Dependencies and integration: tightly coupled to `inet_hashtables`, `request_sock`, reuseport groups, TCP state constants, IPv4 routing (`ip_route_output_flow()`), `xfrm`, and conditional IPv6 logic behind `CONFIG_IPV6`.
- Concurrency and risks: heavy lock/RCU choreography around `bhash`/`bhash2`, timer ownership, and request migration; wildcard address comparison is subtle for v4-mapped IPv6 and `IPV6_V6ONLY`; bind conflict behavior depends on `sk_reuse`, `sk_reuseport`, UID matching, and time-wait state.
- Study notes: the file is a central control plane for listener sockets; the fast path is encoded in `fastreuse`/`fastreuseport` bucket state, while failure paths mostly guard against stale request ownership, closed reuseport groups, and inconsistent bind hash state.
