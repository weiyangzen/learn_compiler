# Research: sources/bpf-next/drivers/infiniband/core/rw.c

Source group: `group-001968-79ad5ce4f072`
Grouped report: `Docs/researches/groups/group-001968-79ad5ce4f072_research.md`

## `sources/bpf-next/drivers/infiniband/core/rw.c`
Purpose: constructs and tears down RDMA READ/WRITE work request chains over scatterlists or `bio_vec`s, optionally using memory registration, integrity MRs, or contiguous IOVA mapping.

- Important symbols: init APIs `rdma_rw_ctx_init()`, `rdma_rw_ctx_init_bvec()`, `rdma_rw_ctx_signature_init()`; posting/chain APIs `rdma_rw_ctx_wrs()`, `rdma_rw_ctx_post()`; destroy APIs `rdma_rw_ctx_destroy()`, `rdma_rw_ctx_destroy_bvec()`, `rdma_rw_ctx_destroy_signature()`; sizing helpers `rdma_rw_mr_factor()`, `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, `rdma_rw_init_mrs()`, `rdma_rw_cleanup_mrs()`.
- Strategy selection: chooses among `RDMA_RW_SINGLE_WR`, `RDMA_RW_MULTI_WR`, `RDMA_RW_MR`, `RDMA_RW_SIG_MR`, and `RDMA_RW_IOVA`. iWARP and `force_mr` require MR paths in some cases; multi-bvec path prefers IOVA coalescing before falling back to direct DMA-mapped SGEs.
- Dependencies: QP capabilities (`max_read_sge`, `max_write_sge`, `attrs.max_sgl_rd`, fast-reg page-list lengths), MR pools (`ib_mr_pool_*`), DMA mapping APIs, scatterlist/sgtable, block-layer `bio_vec` iteration, and integrity/signature support.
- Integration role: performance-critical transport helper used by upper-layer protocols to size queues and build correct SEND chains without duplicating device-specific MR/SGE policy.
- Risks: caller must match init/destroy variant correctly, especially SG versus bvec and IOVA versus MR; pool exhaustion (`-EAGAIN`) is intentionally recoverable only in some paths; queue sizing must account for extra invalidation/registration WRs.
- Study notes: the main policy split is correctness-required MR use for iWARP versus optimization-driven MR use elsewhere. `rdma_rw_ctx_wrs()` is the point where MR keys are finally updated before posting.
