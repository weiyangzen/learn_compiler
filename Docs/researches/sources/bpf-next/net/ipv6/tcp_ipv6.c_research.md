# Research: sources/bpf-next/net/ipv6/tcp_ipv6.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/tcp_ipv6.c`
- Purpose: the main TCP-over-IPv6 implementation: connect, receive, error handling, SYN/SYN-ACK/request-sock lifecycle, dual-stack mapped-IPv4 behavior, reset/ACK generation, procfs dumping, and protocol registration.
- Important symbols: `ipv6_specific` and `ipv6_mapped` are the AF ops tables; `tcpv6_prot`/`tcpv6_protosw` register the protocol; `tcp6_request_sock_ops` and `tcp_request_sock_ipv6_ops` define IPv6 request-sock behavior including syncookies, MD5, and AO hooks.
- Connection and receive flow: `tcp_v6_connect()` handles native IPv6 plus v4-mapped fallback into `tcp_v4_connect()`; `tcp_v6_rcv()` does lookup, policy/hash/filter checks, time-wait/request-sock handling, and dispatch into `tcp_v6_do_rcv()`; `tcp_v6_syn_recv_sock()` builds accepted child sockets.
- Auth and control-plane integration: MD5 and AO are threaded through reset generation, SYN-ACK/ACK generation, request-sock setup, and child-socket cloning; syncookie hooks are wired through `cookie_v6_*`; procfs dumping is implemented by `tcp6_seq_ops`.
- Dependencies: broad coupling to IPv6 routing, XFRM, secure sequence/timestamp generation, MPTCP, PMTU update paths, PSP policy checks, generic TCP state machine helpers, and optional `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, `CONFIG_SYN_COOKIES`, `CONFIG_PROC_FS`.
- Risks: this is highly stateful code with many protocol forks: native IPv6 vs mapped IPv4, listen vs request-sock vs established vs time-wait, normal handshake vs syncookies, MD5 vs AO. Subtle points include restoring `IP6CB` into `TCP_SKB_CB`, preserving ext-header lengths, and correct RST signing/authentication.
- Study notes: good entry points are `tcp_v6_connect()`, `tcp_v6_rcv()`, `tcp_v6_do_rcv()`, `tcp_v6_syn_recv_sock()`, and `tcp_v6_send_reset()`. Those cover most behavior; the rest is feature glue and registration.
