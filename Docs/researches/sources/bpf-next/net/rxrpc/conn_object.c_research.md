# Research: sources/bpf-next/net/rxrpc/conn_object.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/conn_object.c`
Provides common connection allocation, lookup, wakeup, disconnection, reaping, and destruction logic for both client and service connections. Key symbols are `rxrpc_alloc_connection()`, `rxrpc_find_client_connection_rcu()`, `__rxrpc_disconnect_call()`, `rxrpc_disconnect_call()`, `rxrpc_queue_conn()`, `rxrpc_put_connection()`, and the service reaper `rxrpc_service_connection_reaper()`. Integration role is central lifecycle management across timers, workqueues, service/client caches, and peer/local refs; study risk: `rxrpc_clean_up_connection()` unconditionally calls `rxrpc_kill_client_conn(conn)`, so direction-specific cleanup assumptions should be verified carefully.
