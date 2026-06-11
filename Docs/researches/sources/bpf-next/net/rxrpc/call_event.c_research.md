# Research: sources/bpf-next/net/rxrpc/call_event.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/call_event.c`
This is the per-call event loop: it drains `call->rx_queue`, runs timer expiry logic, proposes/sends ACKs and pings, retransmits lost DATA, and advances transmit state. Important entry points are `rxrpc_propose_ping()`, `rxrpc_propose_delay_ACK()`, `rxrpc_resend_tlp()`, `rxrpc_transmit_some_data()`, and `rxrpc_input_call_event()`, which is effectively the call scheduler invoked by the I/O thread. Risks are high because receive processing, congestion triggers, timeout handling, retransmission, and completion cleanup all interleave here; a concrete visible oddity is `ktime_add_ms(delay, call->tx_backoff)` being called without using its result, so TX backoff does not appear to affect delayed ACK timing.
