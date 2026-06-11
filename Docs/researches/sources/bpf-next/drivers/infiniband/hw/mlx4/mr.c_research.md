# Research: sources/bpf-next/drivers/infiniband/hw/mlx4/mr.c

Source group: `group-001996-abb0978084c2`
Grouped report: `Docs/researches/groups/group-001996-abb0978084c2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx4/mr.c`
- Purpose: memory registration and memory-window implementation for mlx4. It covers DMA MRs, user MRs, fast-reg MRs, MW allocation, MTT programming, and MR re-registration.
- Important symbols:
  - Permission/type translation: `convert_access()`, `to_mlx4_type()`.
  - MR creation paths: `mlx4_ib_get_dma_mr()`, `mlx4_ib_reg_user_mr()`, `mlx4_ib_alloc_mr()`.
  - MTT population: `mlx4_ib_umem_write_mtt()` and `mlx4_set_page()`/`mlx4_ib_map_mr_sg()`.
  - Reregistration: `mlx4_ib_rereg_user_mr()`.
  - Cleanup/allocation helpers for fast-reg page lists: `mlx4_alloc_priv_pages()`, `mlx4_free_priv_pages()`.
- Dependencies/configuration:
  - Uses RDMA umem and scatter-gather iterators, plus mlx4 MR/MW hardware helpers (`mlx4_mr_alloc`, `mlx4_write_mtt`, `mlx4_mr_hw_*`, `mlx4_mw_alloc`).
  - `MLX4_PAGE_SIZE_SUPPORTED` and `MLX4_MR_PAGES_ALIGN` constrain page-size selection and DMA page-map layout.
  - Fast-reg support is capped by `MLX4_MAX_FAST_REG_PAGES`.
- Integration role: backs the `ib_device_ops` MR/MW verbs installed in `main.c`. It is the data path-facing memory translation layer between RDMA core abstractions and mlx4 MPT/MTT hardware objects.
- Risks:
  - `mlx4_get_umem_mr()` deliberately upgrades access to writable in some cases to make later rereg possible; this is subtle permission behavior.
  - `mlx4_ib_rereg_user_mr()` mutates live hardware state in stages; failures after partial changes rely on later deregistration cleanup.
  - Fast-reg page array handling depends on correct DMA sync ordering around `ib_sg_to_pages()`.
  - Page-size choice differs between initial registration (`mlx4_ib_umem_calc_optimal_mtt_size`) and rereg transport changes (`PAGE_SHIFT` path), which is worth checking for behavioral differences.
- Study notes: start with `mlx4_ib_reg_user_mr()` for the normal flow, then compare it to `mlx4_ib_rereg_user_mr()` to see what state is reused vs rebuilt.
