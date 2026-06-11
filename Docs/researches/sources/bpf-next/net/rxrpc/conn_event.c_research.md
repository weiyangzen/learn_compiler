# Research: sources/bpf-next/net/rxrpc/conn_event.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/conn_event.c`
Handles connection-scoped events that are not normal call payload: security challenge/response, connection aborts, cached terminal ACK/ABORT retransmits, and propagation of connection aborts to attached calls. Important routines are `rxrpc_abort_conn()`, `rxrpc_conn_retransmit_call()`, `rxrpc_process_event()`, `rxrpc_process_delayed_final_acks()`, `rxrpc_input_conn_packet()`, and `rxrpc_input_conn_event()`. It integrates tightly with the security vtable and the local I/O thread; main risks are copied/unshared skb handling for in-place crypto, out-of-band challenge routing to sockets, and the fact that final ACK resend state is cached in `conn->channels[]` rather than on the call itself.
