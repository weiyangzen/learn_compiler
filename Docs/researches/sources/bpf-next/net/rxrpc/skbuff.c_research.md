# Research: sources/bpf-next/net/rxrpc/skbuff.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/skbuff.c`
- Purpose: tiny accounting/tracing wrapper layer around `sk_buff` lifetime events in RxRPC.
- Important symbols: `rxrpc_new_skb()`, `rxrpc_see_skb()`, `rxrpc_get_skb()`, `rxrpc_free_skb()`, `rxrpc_purge_queue()`, and the `select_skb_count()` macro.
- Dependencies/configuration: depends on global atomic counters such as `rxrpc_n_rx_skbs` and tracepoints like `trace_rxrpc_skb()`.
- Integration role: standardizes how RxRPC tracks skb allocations, references, frees, and queue purges for debugging and telemetry.
- Risks: the counter tracks the RxRPC accounting model, not necessarily a pure object-count; callers need to use these helpers consistently or traces become misleading.
- Study notes: this file is instrumentation support, not packet-processing logic.
