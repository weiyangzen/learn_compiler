# Research: sources/bpf-next/net/ipv4/tcp_ipv4.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

## `sources/bpf-next/net/ipv4/tcp_ipv4.c`
Purpose: main IPv4-specific TCP implementation. It binds generic TCP state machinery to AF_INET for connect, RX/TX control packets, ICMP handling, request sockets, TIME_WAIT interaction, `/proc/net/tcp`, BPF iterators, and per-net namespace initialization.

Important symbols/configuration:
- `tcp_hashinfo`, `ipv4_tcp_sk`, `tcp_prot`, `ipv4_specific`, `tcp_request_sock_ops`, `tcp_request_sock_ipv4_ops` are the core registration points.
- Active open path: `tcp_v4_pre_connect()`, `tcp_v4_connect()`, `tcp_v4_init_seq_and_ts_off()`.
- Error/PMTU path: `tcp_v4_err()`, `tcp_v4_mtu_reduced()`, `tcp_ld_RTO_revert()`.
- Control packet generation: `tcp_v4_send_reset()`, `tcp_v4_send_ack()`, `tcp_v4_timewait_ack()`, `tcp_v4_reqsk_send_ack()`, `tcp_v4_send_synack()`.
- RX path: `tcp_v4_rcv()`, `tcp_v4_do_rcv()`, `tcp_add_backlog()`, `tcp_v4_fill_cb()`.
- Optional auth support is heavily compiled by `CONFIG_TCP_MD5SIG` and `CONFIG_TCP_AO`; syncookies, procfs, and BPF iterator code are also feature-gated.

Dependencies/integration:
- Deeply coupled to routing (`ip_route_connect`, `dst`, PMTU), inet hash tables, request/timewait sockets, XFRM, TCP AO/MD5, Fast Open, syncookies, PSP policy hooks, BPF cgroup connect hook, and per-net sysctls.
- Supplies the IPv4 half of `struct proto tcp_prot`, so most higher-layer TCP code reaches IPv4 through this file’s callbacks.

Risks:
- Concurrency is central: lockless lookups, RCU, per-CPU control sockets, BH locking, refcount transfers on TIME_WAIT reuse, and backlog coalescing are easy bug surfaces.
- Reset/ACK generation mixes AO, MD5, MPTCP reset options, transparent proxying, and routing assumptions; regressions here can become interoperability or security issues.
- The RX path has many state-dependent branches (`LISTEN`, `NEW_SYN_RECV`, `TIME_WAIT`, established), so small changes can break rare handshake or ICMP cases.

Study notes:
- Read it as four subsystems: active open, ICMP/error handling, RX state dispatch, and observability/registration.
- The procfs/BPF iterator code is not protocol logic, but it exposes the structure of listen/ehash storage and locking.
- `tcp_v4_rcv()` plus `tcp_v4_do_rcv()` is the best entry point for understanding packet flow.
