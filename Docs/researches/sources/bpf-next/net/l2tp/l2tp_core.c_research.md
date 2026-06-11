# Research: sources/bpf-next/net/l2tp/l2tp_core.c

Source group: `group-004085-cf650e8e476a`
Grouped report: `Docs/researches/groups/group-004085-cf650e8e476a_research.md`

## `sources/bpf-next/net/l2tp/l2tp_core.c`
- Purpose: common L2TP dataplane/runtime core for tunnel/session lifetime, lookup tables, receive sequencing/reordering, transmit encapsulation, and per-net cleanup.
- Important symbols: `struct l2tp_net` owns per-net tunnel/session IDRs and v3 collision hash; `l2tp_tunnel_register()` and `l2tp_session_register()` publish objects; `l2tp_recv_common()` handles cookie checks, sequence parsing, reorder queueing, and handoff; `l2tp_xmit_skb()` and `l2tp_xmit_core()` build L2TP/UDP/IP headers and queue packets; `l2tp_wq` serializes async delete work.
- Dependencies: relies on `l2tp_core.h`, socket APIs, UDP tunnel helpers, IPv4/IPv6 routing and checksum helpers, XFRM-related helpers, tracepoints via `trace.h`, per-net registration, IDR/RCU/list primitives.
- Integration role: all higher-level modules (`l2tp_eth`, `l2tp_ip`, `l2tp_ip6`, netlink-driven pseudowires) depend on this file’s exported tunnel/session APIs and shared packet-processing helpers.
- Risks: v3 session-ID collision handling is subtle (`l2tp_session_collision_add/del`, `hlist`, `coll_list` refcounts); async delete uses workqueues plus reference counting and can race with namespace exit; receive reordering has several recovery heuristics (`reorder_skip`, `nr_oos_count`) that affect correctness under loss/reordering.
- Study notes: follow lifecycle in order: `l2tp_tunnel_create()` -> `l2tp_tunnel_register()` -> `l2tp_session_create()` -> `l2tp_session_register()`. For dataplane, compare `l2tp_udp_encap_recv()`/`l2tp_recv_common()` with `l2tp_xmit_core()`.
