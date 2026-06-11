# Research: sources/bpf-next/include/trace/events/rxrpc.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/rxrpc.h`
- Purpose: defines the AF_RXRPC tracepoint schema and most of the symbolic vocab for RxRPC state, packet flow, congestion control, PMTU discovery, timers, retransmit, security handshakes, and object lifetime/refcount debugging.
- Important symbols/configuration: large `EM`/`E_` macro tables build compact `__mode(byte)` enums plus `TRACE_DEFINE_ENUM()` exports and `__print_symbolic()` mappings; many `TRACE_EVENT`s snapshot live protocol structs such as `rxrpc_call`, `rxrpc_connection`, `rxrpc_peer`, `rxrpc_skb_priv`, `rxrpc_txqueue`, and wire headers.
- Dependencies/integration/risk/study notes: depends on Linux tracepoint infrastructure plus many RxRPC-internal types and fields; inclusion pattern is standard with `TRACE_HEADER_MULTI_READ` and trailing `<trace/define_trace.h>`. Visible risks: `enum rxrpc_propose_ack_outcome { rxrpc_propose_ack_outcomes }` references a macro not shown here, so this file relies on an external definition or would fail; many tracepoints dereference deep internal state, so field renames/layout changes in RxRPC are tightly coupled to this header.
