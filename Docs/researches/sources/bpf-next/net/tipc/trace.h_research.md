# Research: sources/bpf-next/net/tipc/trace.h

Source group: `group-004151-a8cc52c5ae6e`
Grouped report: `Docs/researches/groups/group-004151-a8cc52c5ae6e_research.md`

## `sources/bpf-next/net/tipc/trace.h`
Defines the TIPC tracepoint taxonomy, dump-size constants, symbolic pretty-printers, and event classes for SKBs, lists, sockets, links, nodes, FSMs, and L2 device events. Important integration pieces are the exported dump helpers, `tipc_sk_filtering()`, and the `DECLARE_EVENT_CLASS` / `DEFINE_EVENT*` blocks that bind TIPC runtime state to the kernel tracing ABI.

It depends on multiple subsystem headers (`core.h`, `link.h`, `socket.h`, `node.h`) because traces span the whole TIPC stack. Main study notes are the conditional socket trace filtering and the fact that trace payload shape is effectively ABI-like for tooling, even though it is compile-time macro code.
