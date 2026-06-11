# Research: sources/bpf-next/net/rxrpc/txbuf.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/txbuf.c`
- Purpose: allocation, tracing, and refcounted lifetime management for RxRPC transmit buffers.
- Important symbols: `rxrpc_alloc_data_txbuf()` allocates `struct rxrpc_txbuf` plus payload storage from the connection’s page-frag allocator; `rxrpc_see_txbuf()` traces; `rxrpc_put_txbuf()` decrements refcount and frees; global counters `rxrpc_txbuf_debug_ids` and `rxrpc_nr_txbuf`.
- Dependencies/configuration: uses `page_frag_alloc_align()` under `call->conn->tx_data_alloc_lock`, buffer layout knowledge (`struct rxrpc_jumbo_header`), and per-call sequencing via `call->send_top + 1`.
- Integration role: this is the storage unit later filled, secured, queued, retransmitted, and freed by the send path.
- Risks: allocation and free behavior rely on the page-frag API and stored interior pointer semantics; sequence assignment assumes caller serialization; buffer layout deliberately omits a full wire header to avoid zerocopy corruption issues.
- Study notes: understand `doff` and `txb->data` placement before reading security-layer code that writes headers/trailers.
