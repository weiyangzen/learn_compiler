# Research: sources/bpf-next/net/sunrpc/xprtrdma/rpc_rdma.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/rpc_rdma.c`
- Purpose: client-side RPC-over-RDMA message construction and reply decoding. It chooses inline vs chunked transfer modes, encodes Read/Write/Reply chunk lists, builds Send SGEs, decodes replies, and hands completions back to the generic SUNRPC transport.
- Important symbols:
  - `rpcrdma_set_max_header_sizes()` derives `re_max_inline_send` / `re_max_inline_recv` from endpoint inline limits and worst-case header size.
  - `rpcrdma_args_inline()`, `rpcrdma_results_inline()`, `rpcrdma_nonpayload_inline()` decide whether request args or reply payload/non-payload can stay inline.
  - `rpcrdma_encode_read_list()`, `rpcrdma_encode_write_list()`, `rpcrdma_encode_reply_chunk()` marshal the protocol chunk lists after registering MRs via `rpcrdma_mr_prepare()`.
  - `rpcrdma_prepare_send_sges()` and helpers (`*_pullup`, `*_mapped`, `*_readch`) build the actual `ib_sge` array for the Send WR.
  - `rpcrdma_marshal_req()` is the top-level request path; `rpcrdma_reply_handler()` / `rpcrdma_complete_rqst()` are the top-level reply path.
- Dependencies:
  - Heavy use of XDR helpers (`xdr_stream`, `xdr_reserve_space`, `xdr_inline_decode`), kernel page APIs, and RDMA verbs DMA mapping.
  - Depends on xprtrdma internals from `xprt_rdma.h`: MR pool management, FRWR mapping/unmapping, send context pool, reply buffer lifecycle, stats, and tracepoints.
  - Optional backchannel logic is gated by `CONFIG_SUNRPC_BACKCHANNEL`.
- Integration role:
  - Sits between generic client RPC requests (`struct rpc_rqst`) and the lower-level verbs/FRWR layers in `verbs.c` / transport send paths.
  - Maintains transport-level credit/congestion window via `rpcrdma_update_cwnd()` and `rpcrdma_reset_cwnd()`.
  - Reply fixup path (`rpcrdma_inline_fixup`) reconstructs `rq_rcv_buf` from inline receive data and already-completed RDMA Write/Reply chunk placement.
- Risks / constraints:
  - Several protocol combinations are explicitly unsupported or only partially supported, especially mixed Read/Write/Reply list combinations.
  - Many flows assume exact ownership and ordering of send completions, local invalidation completions, and pinned request lifetime via `kref`.
  - Inline/non-inline decisions depend on device SGE limits and inline thresholds; off-by-one or buffer-size mistakes become wire-format or DMA faults.
  - Sparse receive pages are lazily allocated only for specific callers; failure returns `-ENOBUFS`.
- Study notes:
  - Follow `rpcrdma_marshal_req()` first; it is the control-flow hub for request mode selection.
  - Then study `rpcrdma_prepare_send_sges()` together with MR preparation to understand how wire encoding and DMA setup are coupled.
  - On reply handling, compare `rpcrdma_decode_msg()` vs `rpcrdma_decode_nomsg()` to see the inline vs reply-chunk receive model.
