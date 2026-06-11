# Research: sources/bpf-next/include/net/request_sock.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/request_sock.h`
- Purpose: generic request-socket infrastructure used by connection-oriented protocols during half-open/accept-queue phases.
- Important symbols: `struct request_sock_ops`, `struct request_sock`, `struct request_sock_queue`, `struct fastopen_queue`, helpers for queue add/remove/length, `skb_steal_sock`, and `tcp_synack_window`.
- Dependencies: slab, spinlock, refcounting, socket core, timers, reset reasons.
- Integration role: TCP and similar protocols use this mini-socket abstraction to represent pending connection requests, manage TFO state, and hand off to accept queues.
- Risks/study notes: `skb_steal_sock()` has special syncookie/TCP_NEW_SYN_RECV logic; queue accounting distinguishes “young” requests; TFO state lives alongside normal accept queue with extra lifetime complexity.
