# Research: sources/bpf-next/drivers/infiniband/hw/cxgb4/mem.c

Source group: `group-001976-db04570b7809`
Grouped report: `Docs/researches/groups/group-001976-db04570b7809_research.md`

## `sources/bpf-next/drivers/infiniband/hw/cxgb4/mem.c`
- Purpose: memory registration layer for MRs/MWs/TPT/PBL programming. It allocates STAGs, writes page lists into adapter memory, programs TPT entries, and implements kernel/user MR registration and deregistration.
- Important symbols/configuration: module params `use_dsgl` and `inline_threshold`; write paths `_c4iw_write_mem_inline()`, `_c4iw_write_mem_dma_aligned()`, `_c4iw_write_mem_dma()`, `write_adapter_mem()`; TPT/PBL helpers `write_tpt_entry()`, `write_pbl()`, `allocate_stag()`, `register_mem()`, `dereg_mem()`; verbs entry points `c4iw_get_dma_mr()`, `c4iw_reg_user_mr()`, `c4iw_alloc_mr()`, `c4iw_map_mr_sg()`, `c4iw_dereg_mr()`.
- Dependencies: ULPTX memory-write WR formats, DMA mapping APIs, `ib_umem`/DMA-block iterators, resource pools (`c4iw_pblpool_alloc/free`, TPT table), and firmware completion waiting through `c4iw_wr_wait`.
- Integration role: turns RDMA core MR requests into Chelsio adapter-resident translation structures. Registered MRs are inserted into `rhp->mrs` and later referenced by CQE/error handling and invalidate paths.
- Risks: hardware-specific limits matter; `mr_exceeds_hw_limits()` rejects large MRs on T4/T5. Registration is multi-stage, so failures must unwind PBL allocation, TPT programming, DMA memory, and xarray insertion. DMA-write path falls back to inline on mapping failure, which preserves function but changes performance behavior.
- Study notes: follow user MR registration as `ib_umem_get -> alloc_pbl -> write_pbl -> write_tpt_entry -> finish_mem_reg`. `c4iw_invalidate_mr()` only marks software state invalid in the xarray object; actual STAG teardown still goes through deregistration.
