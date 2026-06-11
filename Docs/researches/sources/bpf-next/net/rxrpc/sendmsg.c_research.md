# Research: sources/bpf-next/net/rxrpc/sendmsg.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/rxrpc/sendmsg.c`
- Purpose: AF_RXRPC transmit-side implementation for `sendmsg()`, including client-call creation, control-message parsing, queueing of DATA packets, and kernel-facing helpers for sending, aborting, and setting Tx length.
- Important symbols: `rxrpc_propose_abort()` schedules aborts via lockless `smp_store_release()` on `call->send_abort`; `rxrpc_send_data()` is the main data path; `rxrpc_sendmsg_cmsg()` parses `SOL_RXRPC` cmsgs such as `RXRPC_USER_CALL_ID`, `RXRPC_ABORT`, `RXRPC_TX_LENGTH`, and timeout settings; `rxrpc_do_sendmsg()` is the userspace entry path; `rxrpc_kernel_send_data()`, `rxrpc_kernel_abort_call()`, and `rxrpc_kernel_set_tx_length()` are exported kernel APIs.
- Dependencies/configuration: tightly coupled to `struct rxrpc_call`, `struct rxrpc_conn`, security ops (`alloc_txbuf()`, `secure_packet()`, `rxrpc_init_client_conn_security()`), wait queues, socket timeouts, and internal tracing/statistics hooks from `ar-internal.h`.
- Integration role: bridges userspace `sendmsg()` and in-kernel services onto the same call state machine, enforces send-window backpressure, and hands fully secured `rxrpc_txbuf`s into the per-call transmit queue.
- Risks: locking is subtle because `rxrpc_send_data()` may drop `call->user_mutex` while waiting for Tx window space and then reload state; send validity depends on call state and `tx_total_len` invariants; queue sequencing relies on ordered `send_top` publication; timeout handling is worth checking closely for unit consistency in the hard-timeout path.
- Study notes: follow the path `rxrpc_do_sendmsg()` -> `rxrpc_sendmsg_cmsg()`/call lookup -> `rxrpc_send_data()` -> `rxrpc_queue_packet()` to understand the protocol-facing transmit lifecycle.
