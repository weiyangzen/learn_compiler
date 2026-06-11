# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_backchannel.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_backchannel.c`
- Purpose: server-side support for reverse-direction RPCs over an established RPC/RDMA connection: processing backchannel replies and sending backchannel calls.
- Important symbols:
  - `svc_rdma_handle_bc_reply()` matches incoming reverse-direction replies by XID, copies inline reply data into the waiting client-side `rpc_rqst`, updates backchannel credits, and completes the request.
  - `rpcrdma_bc_send_request()` builds a minimal RDMA_MSG header with empty chunk lists and sends a reverse-direction call.
  - `xprt_rdma_bc_allocate()` / `xprt_rdma_bc_free()` manage per-call buffers for the client-side RPC engine embedded in the server.
  - `xprt_setup_rdma_bc()` constructs the synthetic `rpc_xprt` used for backchannel traffic and binds it to `svc_xprt->xpt_bc_xprt`.
  - `xprt_rdma_bc_procs` and `xprt_rdma_bc` register the backchannel transport class/ops.
- Dependencies:
  - Reuses service-side send infrastructure (`svc_rdma_send_ctxt_get`, `svc_rdma_map_reply_msg`, `svc_rdma_post_send`) but presents a client-style `rpc_xprt_ops` surface to SUNRPC backchannel logic.
- Integration role:
  - Bridges server transport state (`svcxprt_rdma`) with client-side RPC request machinery for callbacks/reverse RPCs.
  - Tightly coupled with backchannel detection in client `rpc_rdma.c` and server receive classification in `svc_rdma_recvfrom.c`.
- Risks / constraints:
  - Does not support chunks for backchannel sends; assumes small fully-inline traffic.
  - `svc_rdma_bc_sendto()` may still block on SQ availability despite comments minimizing blocking.
  - Buffer allocation assumes `rq_callsize <= PAGE_SIZE`; larger backchannel requests are rejected.
- Study notes:
  - Treat this as a special-purpose adapter layer, not the main fast path.
  - The backchannel credit window is maintained separately via `rb_bc_max_requests` / `rb_bc_srv_max_requests`.
