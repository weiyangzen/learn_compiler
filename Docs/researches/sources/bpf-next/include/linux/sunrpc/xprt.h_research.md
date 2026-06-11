# Research: sources/bpf-next/include/linux/sunrpc/xprt.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xprt.h`
Purpose: core RPC client transport abstraction and request object definition. Important symbols/config: `struct rpc_rqst`, `struct rpc_xprt_ops`, transport IDs (`XPRT_TRANSPORT_*`), `struct xprtsec_parms`, `struct rpc_xprt`, `struct xprt_create`, state bits (`XPRT_*`), slot/backlog/cwnd constants, and the generic transport API (`xprt_connect()`, `xprt_reserve()`, `xprt_transmit()`, `xprt_complete_rqst()`). Dependencies/integration: sits beneath `rpc_clnt` and above concrete transports like sockets/RDMA, handling slot allocation, congestion accounting, send/receive queues, backchannel, and reconnect policy. Risks/study notes: this is a major correctness hotspot: queue membership, slot ownership, cwnd/cong bookkeeping, receive-queue XID lookup, and connection-state bit transitions all interact; some fields are dual-used by backchannel and security code.
