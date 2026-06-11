# Research: sources/bpf-next/net/rxrpc/oob.c

Source group: `group-004127-6ea2adb55e9c`
Grouped report: `Docs/researches/groups/group-004127-6ea2adb55e9c_research.md`

## `sources/bpf-next/net/rxrpc/oob.c`
- Purpose: implements out-of-band message delivery and response, primarily for security challenges. `rxrpc_notify_socket_oob()` queues OOB skbs with a monotonic `oob_id`, `rxrpc_add_pending_oob()` tracks response-needed skbs in an rb-tree, and `rxrpc_sendmsg_oob()` parses `SOL_RXRPC` cmsgs to drive `rxrpc_respond_to_oob()`.
- Integration/risk/study: depends on socket OOB queues, security ops (`sendmsg_respond_to_challenge`), and exported kernel helpers such as `rxrpc_kernel_query_oob()`, `rxrpc_kernel_dequeue_oob()`, and `rxrpc_kernel_reject_challenge()`. The pending tree assumes append-only ID growth with no wrap, and the userspace interface currently only supports responding to `RXRPC_OOB_CHALLENGE`.
