# Research: sources/bpf-next/net/rxrpc/io_thread.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/io_thread.c`
Implements packet ingress and the dedicated local-endpoint I/O thread. `rxrpc_encap_rcv()` and `rxrpc_error_report()` enqueue marked skbs onto `local->rx_queue`; `rxrpc_input_packet()` and `rxrpc_input_packet_on_conn()` parse and route them to version handling, connection handlers, existing calls, or `rxrpc_new_incoming_call()`; `rxrpc_io_thread()` drains packet queues plus connection/call attend queues and client-call setup work. Integration role is the subsystem’s serialization point; risks are single-thread bottleneck behavior, subtle RCU use around `sk_user_data`, and the reject-by-`skb->mark` convention that couples parsing with the outbound error path.
