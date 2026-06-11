# Research: sources/bpf-next/net/sunrpc/xprtrdma/backchannel.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/backchannel.c`
Purpose: RPC/RDMA backchannel support for reverse-direction RPCs, including request preallocation, receive-call handling, and reply marshalling/sending.

Important symbols/configuration:
- Setup/capacity: `xprt_rdma_bc_setup`, `xprt_rdma_bc_maxpayload`, `xprt_rdma_bc_max_slots`.
- Reply path: `rpcrdma_bc_marshal_reply`, `xprt_rdma_bc_send_reply`.
- Resource management: `xprt_rdma_bc_destroy`, `xprt_rdma_bc_free_rqst`, `rpcrdma_bc_rqst_get`.
- Receive path: `rpcrdma_bc_receive_call` builds `rq_rcv_buf` directly from receive buffer and enqueues via `xprt_enqueue_bc_request`.

Dependencies/integration role:
- Bridges RDMA transport internals (`rpcrdma_req`, `rpcrdma_rep`, `frwr_send`) with generic backchannel RPC request handling.
- Uses client transport congestion credits and request refs (`xprt_request_get_cong`, `xprt_put`).

Risks:
- Backchannel resource caps are enforced with `RPCRDMA_BACKWARD_WRS`; overflow forces disconnect.
- Receive buffer ownership is delicate: `req->rl_reply` pins the RDMA reply buffer until upper-layer completion.
- `xprt_rdma_bc_send_reply` treats marshal/send failures as reconnect-worthy in some cases and permanent in others.

Study notes:
- Trace one backchannel request lifecycle:
- RDMA receive -> `rpcrdma_bc_receive_call` -> upper layer decode/service -> `xprt_rdma_bc_send_reply` -> `xprt_rdma_bc_free_rqst`.
