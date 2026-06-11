# Research: sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_recvfrom.c

Source group: `group-004147-2e8f4d026aa8`
Grouped report: `Docs/researches/groups/group-004147-2e8f4d026aa8_research.md`

## `sources/bpf-next/net/sunrpc/xprtrdma/svc_rdma_recvfrom.c`
- Purpose: server-side receive path. It converts Receive completions and later RDMA Read completions into a fully assembled `svc_rqst->rq_arg` RPC Call message.
- Important symbols:
  - Receive context lifecycle: `svc_rdma_recv_ctxt_alloc()`, `svc_rdma_recv_ctxt_get()`, `svc_rdma_recv_ctxt_put()`, `svc_rdma_recv_ctxts_destroy()`.
  - Receive posting/completion: `svc_rdma_post_recvs()`, `svc_rdma_refresh_recvs()`, `svc_rdma_wc_receive()`.
  - Header decode and validation: `svc_rdma_xdr_decode_req()`, `xdr_check_read_list()`, `xdr_check_write_list()`, `xdr_check_reply_chunk()`.
  - Read completion assembly: `svc_rdma_read_complete_*()` and `svc_rdma_read_complete()`.
  - Main entry: `svc_rdma_recvfrom()`.
- Dependencies:
  - Consumes parsed chunk list helpers from `svc_rdma_pcl.c`.
  - Delegates RDMA Read execution to `svc_rdma_process_read_list()` in `svc_rdma_rw.c`.
  - Uses generic svc transport queueing flags (`XPT_DATA`, `svc_xprt_enqueue`, `svc_xprt_received`).
  - Backchannel reply detection defers to `svc_rdma_handle_bc_reply()`.
- Integration role:
  - This is the main inbound service datapath: Receive CQ -> queued receive context -> protocol header validation -> either immediate request delivery, deferred RDMA Reads, or backchannel reply handling.
  - Also computes `rc_inv_rkey` when remote invalidation is safe.
- Risks / constraints:
  - Many validation routines leave the decode stream in an undefined state on failure; callers must abort cleanly.
  - Header parsing assumes the complete transport header is in the inline receive buffer head iovec.
  - Reverse-direction reply detection depends on fixed-layout assumptions: `rdma_msg`, empty chunk lists, and RPC direction field at a fixed offset.
  - Error handling often closes the connection after malformed read-list or posting failures, preferring replay over partial progress.
- Study notes:
  - Read the long file comment first; it accurately explains the two-phase receive model.
  - The split between `sc_rq_dto_q` and `sc_read_complete_q` is central: first queue is Receive completions, second is fully pulled long-message completions.
