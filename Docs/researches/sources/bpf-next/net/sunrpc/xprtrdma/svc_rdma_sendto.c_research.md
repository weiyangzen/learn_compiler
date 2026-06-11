# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_sendto.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_sendto.c`
- Purpose: server-side reply transmission path. It encodes the RPC/RDMA reply header, prepares optional RDMA Writes/Reply chunk WRs, maps inline send payload, and posts the Send.
- Important symbols:
  - Send context lifecycle: `svc_rdma_send_ctxt_alloc()`, `svc_rdma_send_ctxt_get()`, `svc_rdma_send_ctxt_put()`, `svc_rdma_send_ctxts_destroy()`.
  - SQ accounting/fairness: `svc_rdma_sq_wait()`, `svc_rdma_wake_send_waiters()`, `svc_rdma_post_send_err()`, `svc_rdma_wc_send()`, `svc_rdma_post_send()`.
  - Header encoding: `svc_rdma_encode_read_list()`, `svc_rdma_encode_write_list()`, `svc_rdma_encode_reply_chunk()`.
  - Payload prep: `svc_rdma_map_reply_msg()`, `svc_rdma_pull_up_needed()`, `svc_rdma_pull_up_reply_msg()`, `svc_rdma_save_io_pages()`.
  - Main entry: `svc_rdma_sendto()`.
  - ULP hook: `svc_rdma_result_payload()` tags result payload regions for Write chunks.
- Dependencies:
  - Consumes parsed chunk metadata and write/reply WR chains from `svc_rdma_rw.c`.
  - Uses XDR encode helpers, RDMA DMA mapping, and generic service transport close/deferred-close APIs.
- Integration role:
  - This is the main outbound service datapath: ULP reply `xdr_buf` -> optional RDMA Write/Reply chunk offload -> inline/pull-up Send -> send completion cleanup.
  - Implements server-side flow-control use of `rdma->sc_fc_credits`.
- Risks / constraints:
  - Send queue fairness relies on ticket counters; every waiter must advance `sc_sq_ticket_tail` on both success and close.
  - Pull-up mode changes payload ownership/layout by copying non-payload inline data into the transport header buffer.
  - The code assumes send completion occurs after all chained Write WRs, and that CQ handlers do not race in a way that frees pages before DMA unmap.
  - Reply-chunk overflow (`-E2BIG`) is converted into an `RDMA_ERROR` reply after already-posted Write WRs are preserved.
- Study notes:
  - `svc_rdma_sendto()` is the high-level control point.
  - `pcl_process_nonpayloads()` is the key abstraction for understanding what stays inline when Write/Reply chunks are present.
