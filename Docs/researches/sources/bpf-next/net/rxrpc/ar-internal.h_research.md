# Research: sources/bpf-next/net/rxrpc/ar-internal.h

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/ar-internal.h`
Central private header for AF_RXRPC: it defines the subsystem’s state machines, core object layouts (`rxrpc_net`, `rxrpc_sock`, `rxrpc_local`, `rxrpc_peer`, `rxrpc_bundle`, `rxrpc_connection`, `rxrpc_call`, `rxrpc_txbuf`, `rxrpc_txqueue`), packet-private metadata (`rxrpc_skb_priv` must fit `sk_buff::cb`), security vtable (`struct rxrpc_security`), and a large cross-file extern surface. Integration is lock/refcount/timer driven: many inline helpers encode ordering rules (`smp_store_release`/`smp_load_acquire` for call and connection state, serial allocators, queue helpers, sequence comparisons, window math). Main risks are architectural coupling, subtle lifetime rules across RCU/workqueues/timers, and ABI-like constraints hidden in layout comments and bitfields; study this first if tracing any call or connection path.
