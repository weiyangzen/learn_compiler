# Research: sources/bpf-next/net/ipv4/tcp_fastopen.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_fastopen.c`
- Purpose: TCP Fast Open implementation support: request-socket lifetime management, cookie key/context handling, passive/active Fast Open decision logic, and active blackhole mitigation.
- Important symbols/config: request handling via `reqsk_fastopen_remove()`; key/context routines `tcp_fastopen_init_key_once()`, `tcp_fastopen_reset_cipher()`, `tcp_fastopen_get_cipher()`, cookie generation/check helpers; passive path `tcp_try_fastopen()`; active path `tcp_fastopen_cookie_check()`, `tcp_fastopen_defer_connect()`, and blackhole controls.
- Core logic: passive side validates/generates SipHash-based cookies from src/dst addresses, optionally creates a child socket before 3WHS completes (`tcp_fastopen_create_child()`), and queues SYN payload/FIN via `tcp_fastopen_add_skb()`. Active side can defer SYN until first write if a cookie is usable.
- Dependencies/integration: ties into listener `fastopen_queue`, request sockets, RCU-published `tcp_fastopen_context`, per-net sysctls (`sysctl_tcp_fastopen`, blackhole timeout), TCP stats, dst metrics, and retransmission timers.
- Concurrency/risks: request lifetime is delicate because child sockets can reference `request_sock` pre-accept; dedicated `fastopenq->lock` protects queue membership and `tfo_listener`. Context/key updates rely on RCU/xchg publishing. Blackhole detection uses ordered stamp/counter memory barriers.
- Study notes: this file is more state-management than cryptography; cookie generation is simple SipHash over address tuples, but the tricky parts are queue/accounting and handshake edge cases.
