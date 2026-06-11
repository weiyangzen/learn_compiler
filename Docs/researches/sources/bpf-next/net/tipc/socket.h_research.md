# Research: sources/bpf-next/net/tipc/socket.h

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/socket.h`
Public internal header for the TIPC socket subsystem: it defines legacy/message-based flow-control constants, receive-buffer sizing limits, and the callable surface used by other TIPC components. The exported entry points show the subsystem boundaries clearly: receive fan-in (`tipc_sk_rcv`, `tipc_sk_mcast_rcv`), hash-table lifecycle, diagnostics/netlink dumping, bind helpers, tracing overload checks, and socket importance control.

Its configuration significance is mostly constant-level: `FLOWCTL_MSG_WIN`, `FLOWCTL_MSG_LIM`, `FLOWCTL_BLK_SZ`, and `RCVBUF_*` shape buffer/window behavior used in `socket.c`. Study note: this header is the quickest map of which socket functionality is consumed externally and which invariants other TIPC files rely on.
