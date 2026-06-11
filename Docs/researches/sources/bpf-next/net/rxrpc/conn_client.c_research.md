# Research: sources/bpf-next/net/rxrpc/conn_client.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/conn_client.c`
Implements client-side connection caching and bundling: bundles group reusable connections by peer/key/security/upgrade attributes, allocate channels to waiting calls, and reap idle connections later for terminal retransmission handling. Key pieces are bundle refcounting, `rxrpc_look_up_bundle()`, `rxrpc_bundle_has_space()`, `rxrpc_activate_channels()`, `rxrpc_disconnect_client_call()`, and the idle-reap logic keyed by `rxrpc_reap_client_connections`, `rxrpc_conn_idle_client_expiry`, and `rxrpc_conn_idle_client_fast_expiry`. Integration sits between client call creation and connection object reuse; study risks are pointer-identity bundle matching, upgrade probing state, delayed final-ACK handling, and ensuring idle-cache refs/unbundle transitions stay balanced.
