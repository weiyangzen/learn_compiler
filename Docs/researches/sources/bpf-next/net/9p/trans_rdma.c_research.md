# Research: sources/bpf-next/net/9p/trans_rdma.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/9p/trans_rdma.c`
Purpose: RDMA-based 9P transport derived conceptually from `trans_fd.c`, replacing poll/workqueue IO with RDMA CM, QP, CQ, and posted send/receive work requests.

Important symbols/configuration:
- `struct p9_trans_rdma` owns CM/QP/CQ resources, semaphores for SQ/RQ depth, state machine, and `excess_rc` accounting.
- RDMA state enum: `P9_RDMA_INIT` through `P9_RDMA_CLOSED`.
- `struct p9_rdma_context` is per-WR completion state; for sends it holds `req`, for receives it holds `rc`.
- `rdma_request` posts a receive buffer first, then posts send, and handles the “posted recv without matching request” case via `excess_rc`.
- `recv_done` parses reply headers, resolves tag with `p9_tag_lookup`, and hands response buffers to the matching request.
- Module config comes from `struct p9_rdma_opts` in `fs_context`; `show_options` exposes `port`, `sq`, `rq`, `timeout`, `privport`.

Dependencies/integration:
- Built on RDMA CM and IB verbs (`rdma_cm.h`, `ib_verbs.h`).
- Uses 9P core request/callback routines and mount option parsing already stored in `v9fs_context`.
- Registers one transport module, `p9_rdma_trans`, with `pooled_rbuffers = true` and `supports_vmalloc = false`.

Risks:
- `p9_cm_event_handler` uses `BUG_ON` for state sequencing; unexpected CM events can crash the kernel rather than degrade gracefully.
- Error path in `rdma_create_trans` always returns `-ENOTCONN`, losing more specific failure causes.
- `recv_done` treats duplicate replies as a hard transport failure by forcing `P9_RDMA_FLUSHING` and `Disconnected`.
- `rdma_close` disconnects and immediately destroys transport resources; correctness depends on RDMA core teardown ordering.
- `rq_sem`/`sq_sem` bound queue depth, but posted receive leakage is manually tracked via `excess_rc`; this is subtle and worth tracing carefully.

Study notes:
- Compare `rdma_request` with `p9_fd_request`: same 9P request lifecycle, very different IO model.
- `excess_rc` is the main transport-specific subtlety; it compensates for the inability to retract a posted receive.
