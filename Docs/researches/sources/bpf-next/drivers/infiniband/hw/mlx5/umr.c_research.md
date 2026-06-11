# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/umr.c

Source group: `group-002001-a1926a7ecc1c`
Grouped report: `Docs/researches/groups/group-002001-a1926a7ecc1c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/umr.c`
- Purpose: UMR execution engine for mkey updates: revoke/reregistration, PAS/XLT programming for normal/ODP/dmabuf/Data Direct MRs, page-shift updates, and recovery of the dedicated kernel UMR QP.
- Important symbols/configuration: lifecycle is `mlx5r_umr_init()`, `mlx5r_umr_resource_init()`, `mlx5r_umr_resource_cleanup()`, `mlx5r_umr_cleanup()`. The dedicated UMR QP is created as `MLX5_IB_QPT_REG_UMR` and driven to RTS by `mlx5r_umr_qp_rst2rts()`. Submission/wait path is `mlx5r_umr_post_send_wait()` over a semaphore-limited shared QP (`MAX_UMR_WR = 128`), with recovery via `mlx5r_umr_recover()` if completions fail. Key data-path APIs are `mlx5r_umr_revoke_mr()`, `mlx5r_umr_rereg_pd_access()`, `mlx5r_umr_update_mr_pas[_range]()`, `mlx5r_umr_update_xlt()`, `mlx5r_umr_update_mr_page_shift()`, and dmabuf/Data Direct specific helpers.
- Dependencies: RDMA ODP and iterators, mlx5 WR/WQE helpers from `wr.h`, ib CQ/QP APIs, DMA mapping, device capability checks for atomic/relaxed-ordering/page-size modification, and Data Direct mkeys.
- Integration role: central mechanism for safe in-place mkey mutation, including fault-time dmabuf remapping and translation-table updates that other MR code can call without hand-assembling UMR WQEs.
- Risks: correctness depends on strict sequencing. The shared UMR QP has explicit recovery state machine (`ACTIVE/RECOVER/ERR` behavior implied by `umrc.state` checks), and failures can poison all future UMR work. XLT buffer allocation falls back to a global emergency page guarded by a mutex, so callers must tolerate serialization under pressure. dmabuf page-size transition logic is intentionally multi-step to avoid transiently valid stale mappings.
- Study notes: understand the WQE builder helpers first (`get_umr_*_mask`, `_mlx5r_umr_init_wqe`, `mlx5r_umr_final_update_xlt`), then the shared-QP execution model, then the higher-level MR update recipes.
