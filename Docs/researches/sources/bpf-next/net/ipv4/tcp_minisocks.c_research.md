# Research: sources/bpf-next/net/ipv4/tcp_minisocks.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

## `sources/bpf-next/net/ipv4/tcp_minisocks.c`
Purpose: lifecycle code for “mini sockets”: request sockets and TIME_WAIT sockets. It handles SYN-RECV validation, child socket creation, TIME_WAIT processing, and final transition from full socket to TIME_WAIT.

Important symbols/configuration:
- TIME_WAIT logic: `tcp_timewait_state_process()`, `tcp_time_wait()`, `tcp_twsk_destructor()`, `tcp_twsk_purge()`.
- Child/request-socket path: `tcp_check_req()`, `tcp_create_openreq_child()`, `tcp_child_process()`.
- Setup helpers: `tcp_openreq_init_rwin()`, `tcp_ecn_openreq_child()`, `tcp_ca_openreq_child()`.
- Optional behavior is gated by TCP AO, TCP MD5, SMC, PSP.

Dependencies/integration:
- Called from IPv4/IPv6 receive paths and handshake code; it is shared TCP machinery, not IPv4-only despite living under `net/ipv4`.
- Depends on request_sock metadata, TCP option parsing, congestion-control assignment, ECN state, TFO, and timewait hash management.

Risks:
- `tcp_check_req()` is extremely protocol-sensitive: ACK validity, PAWS, timestamp echo checks, defer-accept, and overflow handling all interact.
- TIME_WAIT logic mixes RFC behavior with Linux-specific mitigations like OOW ACK rate limiting and RFC1337 handling.
- Child creation clones lots of state from listener/request skb; partial initialization bugs here can surface far from the handshake.

Study notes:
- Best mental split: `tcp_check_req()` handles handshake completion; `tcp_create_openreq_child()` materializes the established socket; `tcp_timewait_state_process()` governs post-close safety.
- Watch how timestamp, ECN, AO/MD5, and cwnd state are transferred into the child.
