# Research: sources/bpf-next/net/sunrpc/xprtrdma/verbs.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/verbs.c`
- Purpose: low-level client RDMA verbs/CM/buffer management. It owns endpoint creation/destruction, CM event handling, send/receive completion handling, buffer pools, request/reply objects, send context ring, MR pool, and receive posting.
- Important symbols:
  - Connection lifecycle: `rpcrdma_ep_create()`, `rpcrdma_xprt_connect()`, `rpcrdma_xprt_disconnect()`, `rpcrdma_cm_event_handler()`, `rpcrdma_update_cm_private()`.
  - Completion handlers: `rpcrdma_wc_send()`, `rpcrdma_wc_receive()`.
  - Send context ring: `rpcrdma_sendctxs_create()`, `rpcrdma_sendctx_get_locked()`, `rpcrdma_sendctx_put_locked()`.
  - Buffer/request/reply object management: `rpcrdma_buffer_create()`, `rpcrdma_req_create()`, `rpcrdma_req_setup()`, `rpcrdma_rep_create()`, `rpcrdma_post_recvs()`.
  - MR pool management: `rpcrdma_mrs_create()`, `rpcrdma_mrs_refresh()`, `rpcrdma_mrs_destroy()`, `rpcrdma_mr_get()`.
  - DMA buffers: `rpcrdma_regbuf_alloc*()`, `__rpcrdma_regbuf_dma_map()`, `rpcrdma_regbuf_realloc()`.
- Dependencies:
  - RDMA CM, CQ/QP/PD APIs, FRWR helpers (`frwr_*`), generic RPC transport disconnect/credit logic, and reply decoding in `rpc_rdma.c`.
- Integration role:
  - This is the resource and completion substrate under the client transport and marshaling layers.
  - It turns transport-level max requests/inline thresholds into concrete CQ/QP/PD resources and object pools.
- Risks / constraints:
  - Lifetime is heavily reference-counted (`rpcrdma_ep_get/put`) and intertwined with CM disconnect events and outstanding receives.
  - The send context ring is lock-free/wait-free only because caller/completion serialization assumptions hold; breaking those assumptions would corrupt ring state.
  - `rpcrdma_post_recvs()` uses `re_receiving` as a critical-section gate to coordinate with disconnect/drain.
  - Connection teardown assumes prior draining so all req/rep/MR objects are back on known lists.
- Study notes:
  - To understand client resource lifetime, read `rpcrdma_xprt_connect()` and `rpcrdma_xprt_disconnect()` together.
  - To understand request send completion reuse, study the send context ring implementation before the higher-level marshal/send code.
