# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_rw.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_rw.c`
- Purpose: server-side RDMA Read/Write engine using `rdma_rw_ctx`. It constructs and posts WR chains for inbound Read chunks and outbound Write/Reply chunks.
- Important symbols:
  - Context cache: `svc_rdma_rw_ctxt`, `svc_rdma_get_rw_ctxt()`, `svc_rdma_put_rw_ctxt()`, `svc_rdma_destroy_rw_ctxts()`.
  - Chunk context lifecycle: `svc_rdma_cc_init()`, `svc_rdma_cc_release()`.
  - Outbound write helpers: `svc_rdma_prepare_write_list()`, `svc_rdma_prepare_reply_chunk()`, `svc_rdma_prepare_write_chunk()`, `svc_rdma_xb_write()`.
  - Inbound read helpers: `svc_rdma_process_read_list()`, `svc_rdma_build_read_segment()`, `svc_rdma_build_read_segment_contig()`, `svc_rdma_read_multiple_chunks()`, `svc_rdma_read_call_chunk()`.
  - Completion handlers: `svc_rdma_write_done()`, `svc_rdma_reply_done()`, `svc_rdma_wc_read_done()`.
  - SQ coordination for read/write WR chains uses `svc_rdma_post_chunk_ctxt()`.
- Dependencies:
  - RDMA core R/W API (`rdma_rw_ctx_init_bvec`, `rdma_rw_ctx_wrs`, `rdma_rw_ctx_destroy_bvec`), server chunk metadata, and send queue accounting helpers from `svc_rdma_sendto.c`.
  - Uses `svcrdma_wq` for async release of write info objects.
- Integration role:
  - Supplies the actual data-movement WRs that complement the control/header work done by recv/send files.
  - Bridges logical chunk semantics to page/bvec/DMA layouts.
- Risks / constraints:
  - Large amounts of state are spread across `wi_seg_no`, `wi_seg_off`, `rc_curpage`, `rc_pageoff`, `rc_page_count`, and `rc_readbytes`; correctness depends on careful monotonic progression.
  - Contiguous-page fast path aggressively replaces `rq_pages[]`; cleanup correctness depends on later ownership transfer into recv contexts.
  - Error codes distinguish protocol-space errors (`-E2BIG`, `-EINVAL`) from local resource failures (`-ENOMEM`, `-EIO`), and callers use that distinction for whether to send `RDMA_ERROR`.
  - Completion ordering assumptions are important: one completion per posted `rdma_rw_ctx`, and deferred close on flush/error.
- Study notes:
  - For incoming long messages, start at `svc_rdma_process_read_list()`.
  - For outgoing replies with Write/Reply chunks, start at `svc_rdma_prepare_write_list()` plus `svc_rdma_prepare_reply_chunk()`.
  - The contiguous allocation fast path is an optimization layer, not required for understanding core protocol semantics.
