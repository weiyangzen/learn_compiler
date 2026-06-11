# Research: sources/bpf-next/net/rxrpc/conn_service.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/conn_service.c`
Service-side connection lookup and publication layer. It uses a peer-local rbtree under a seqlock (`peer->service_conns`) rather than a flat attacker-controlled hash for matching `{epoch,cid}` via `rxrpc_find_service_conn_rcu()`, and provides preallocation/publish/unpublish through `rxrpc_prealloc_service_connection()`, `rxrpc_new_incoming_connection()`, and `rxrpc_unpublish_service_conn()`. Integration ties the first packet of a new service connection to security selection and optional service-ID upgrade; study notes are the lockless tree walk with retry and the explicit `BUG()` if a duplicate live service connection appears.
