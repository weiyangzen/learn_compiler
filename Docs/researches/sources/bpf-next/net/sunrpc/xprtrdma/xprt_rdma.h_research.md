# Research: sources/bpf-next/net/sunrpc/xprtrdma/xprt_rdma.h

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/xprt_rdma.h`
- Purpose: central private header for the SUNRPC RDMA client transport; it defines the transport’s core state objects, limits, inline helpers, and cross-file function contracts.
- Important symbols: `struct rpcrdma_ep` (CM/QP/PD/connection state), `rpcrdma_regbuf` (DMA-mapped registered buffer), `rpcrdma_rep`/`rpcrdma_req` (reply/request lifecycle state), `rpcrdma_mr` (on-demand memory registration metadata), `rpcrdma_buffer` (request/reply/sendctx/MR pools), `rpcrdma_xprt` (embeds `struct rpc_xprt` plus RDMA-specific state).
- Configuration/tunables: reconnect and idle timers (`RPCRDMA_*_TO`), batching limits (`RPCRDMA_MAX_RECV_BATCH`), header/data segment caps (`RPCRDMA_MAX_HDR_SEGS`, `RPCRDMA_MAX_*_SEGS`), and `CONFIG_SUNRPC_BACKCHANNEL` changing `RPCRDMA_BACKWARD_WRS`. Runtime knobs are declared as externs: `xprt_rdma_pad_optimize`, `xprt_rdma_memreg_strategy`, `xprt_rdma_max_inline_read`, `xprt_rdma_max_inline_write`.
- Dependencies: kernel RDMA CM/verbs APIs, SUNRPC core (`rpc_xprt`, `rpc_rqst`, XDR), and RPC/RDMA protocol headers. The prototypes explicitly split implementation across `verbs.c`, `frwr_ops.c`, `rpc_rdma.c`, `transport.c`, and optional `backchannel.c`.
- Integration role: this header is the ABI inside the xprtrdma subsystem; ownership, kref/list linkage, CQE embedding, DMA mapping state, and inline accessor helpers are all standardized here so the transport, marshal, and FRWR layers can cooperate.
- Risks/study notes: many structures embed async completion state and list nodes, so lifetime rules are critical; fixed caps trade safety for throughput; DMA-map helpers assume `rg_device != NULL` is the mapped-state oracle; backchannel capacity is compile-time sized, not dynamic.
