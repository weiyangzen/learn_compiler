# Research: sources/bpf-next/include/linux/sunrpc/svc_rdma.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svc_rdma.h`
Purpose: server-side RPC/RDMA transport internals, including transport object, send/receive contexts, chunk I/O contexts, and cross-file APIs. Important symbols/config: `struct svcxprt_rdma`, `svc_rdma_recv_cid_init()`, `svc_rdma_send_cid_init()`, `struct svc_rdma_recv_ctxt`, `svc_rdma_send_ctxt`, `svc_rdma_write_info`, global tunables like `svcrdma_ord` and `svcrdma_max_requests`, and transport entry points (`svc_rdma_recvfrom`, `svc_rdma_sendto`). Dependencies/integration: depends on `svc_xprt`, `rpc_rdma`, parsed chunk lists, RDMA verbs/CM, workqueues, and percpu counters. Risks/study notes: SQ/RQ crediting, completion ordering, chunk offload state, and context recycling are all concurrency-heavy; inline thresholds and request size tunables are performance and memory tradeoffs.
