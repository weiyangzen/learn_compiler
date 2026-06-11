# Research: sources/bpf-next/net/rxrpc/call_accept.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/call_accept.c`
Implements service-side preallocation and admission of incoming calls. Key paths are `rxrpc_service_prealloc_one()` (fills circular peer/conn/call backlogs and pre-registers service calls by user ID), `rxrpc_alloc_incoming_call()` (consumes prealloc, creates peer/connection on demand), and `rxrpc_new_incoming_call()` (validates service/security, allocates or rejects, notifies app ops, and queues first DATA to the call). It integrates with backlog accounting, service socket state, app callbacks, and connection security challenge startup; the main study risk is the strict backlog invariant `calls >= conns >= peers`, plus races around shutdown/discard and preattached user IDs.
