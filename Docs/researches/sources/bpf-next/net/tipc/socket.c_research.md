# Research: sources/bpf-next/net/tipc/socket.c

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/socket.c`
Core TIPC socket implementation for `SOCK_STREAM`, `SOCK_SEQPACKET`, `SOCK_DGRAM`, and `SOCK_RDM`: it owns socket lifecycle, bind/connect/listen/accept/shutdown, send/receive paths, multicast/group routing, flow control, and netlink/socket-diagnostic export. The central state carrier is `struct tipc_sock`, whose `phdr`, `peer`, window counters, congestion lists, group pointer, and Nagle-related fields are mutated across protocol, timer, and user-facing paths.

Key integration points are TIPC name table, node/link transmit APIs, multicast/group helpers, generic socket wait/poll infrastructure, RCU/rhashtable socket lookup, and tracepoints. Main risks/study areas are concurrency and state transitions: backlog vs receive queue accounting via `dupl_rcvcnt`, wait/wakeup coupling via `tipc_wait_for_cond()` barriers, retransmit/probe timer behavior, subtle handling of partially read SKBs, and mode-dependent semantics when sockets are published, grouped, or in connection setup/teardown.
