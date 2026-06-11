# Research: sources/bpf-next/net/rxrpc/input.c

Source group: `group-004126-bb15def4a50e`
Grouped report: `Docs/researches/groups/group-004126-bb15def4a50e_research.md`

## `sources/bpf-next/net/rxrpc/input.c`
This is the core per-call packet processor: it parses DATA/ACK/ACKALL/ABORT at call scope, manages receive windows and SACK tables, rotates transmit buffers on hard ACK, performs TCP-style congestion control, tracks RTT, and drives phase transitions between request/reply states. Important symbols include `rxrpc_congestion_management()`, `rxrpc_rotate_tx_window()`, `rxrpc_input_data_one()`, `rxrpc_input_split_jumbo()`, `rxrpc_input_ack()`, and `rxrpc_implicit_end_call()`. Integration is broad, touching timers, send path, RACK/TLP, recvmsg queues, and socket notification; main risks are the dense ACK/SACK bookkeeping and the fact that ACK validity/range checks and state mutation are closely interleaved, making this the highest-value file to single-step when debugging protocol behavior.
