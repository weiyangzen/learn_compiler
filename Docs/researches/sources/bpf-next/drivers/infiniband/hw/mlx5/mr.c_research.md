# Research: sources/bpf-next/drivers/infiniband/hw/mlx5/mr.c

Source group: `group-002000-0f51c209e0b2`
Grouped report: `Docs/researches/groups/group-002000-0f51c209e0b2_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mlx5/mr.c`

Purpose: core mlx5 IB memory-region/memory-window lifecycle code. It creates, updates, re-registers, and destroys hardware `mkey` objects for plain DMA MRs, user MRs, ODP/dmabuf MRs, device-memory MRs, integrity MRs, and MWs, and also builds descriptor-backed MRs for UMR-based remapping.

Important symbols/configuration:
- `mkey_max_umr_order()`, `get_unchangeable_access_flags()`: gate behavior on hardware caps such as `umr_extended_translation_offset`, atomic/relaxed-ordering UMR mutability, ATS, and crossing-VHCA support.
- `set_mkc_access_pd_addr_fields()`, `mlx5_ib_create_mkey()`, `destroy_mkey()`: central helpers for composing MKC fields and binding them to mlx5 core create/destroy calls.
- FRMR pool path: `_mlx5_frmr_pool_alloc()`, `mlx5_mr_cache_alloc()`, `mlx5r_create_mkeys()`, `mlx5r_build_frmr_key()`, `mlx5r_frmr_pools_init()`. The vendor key encodes KSM-vs-MTT access mode; `kernel_vendor_key` packs TPH steering tag info.
- Direct registration path: `reg_create()` builds `create_mkey_in`, optionally pre-populates PAS entries, sets `translations_octword_size`, `log_page_size`, ATS, and optional PCIe TPH fields.
- User-facing registration paths: `mlx5_ib_reg_user_mr()`, `mlx5_ib_reg_user_mr_dmabuf()`, `mlx5_ib_reg_dm_mr()`, `mlx5_ib_get_dma_mr()`, plus the crossing-VHCA/data-direct path `reg_user_mr_dmabuf_by_data_direct()`.
- Re-registration: `mlx5_ib_rereg_user_mr()` prefers UMR fast paths via `can_use_umr_rereg_access()`, `can_use_umr_rereg_pas()`, and `umr_rereg_pas()` before falling back to full MR recreation.
- Cleanup: `__mlx5_ib_dereg_mr()` and `mlx5r_handle_mkey_cleanup()` handle pool return, ODP/dmabuf locking, integrity side objects, reg_pages accounting, and descriptor DMA unmapping.
- Integrity / PI support: `mlx5_ib_alloc_pi_mr()`, `mlx5_alloc_integrity_descs()`, `mlx5_ib_map_mr_sg_pi()` manage PSV allocation plus auxiliary KLM/MTT child MRs.
- Descriptor-backed kernel MRs: `mlx5_ib_alloc_mr()`, `mlx5_ib_map_mr_sg()`, `mlx5_ib_sg_to_klms()`, `mlx5_set_page()`.

Dependencies:
- RDMA core types and helpers: `ib_umem`, `ib_umem_odp`, `ib_frmr_pool_*`, `ib_sg_to_pages`, `ib_dm`, `ib_dmah`, uverbs attrs.
- mlx5 internals from local headers: `mlx5_ib.h`, `umr.h`, `dm.h`, `data_direct.h`, `dmah.h`.
- Heavy coupling to hardware capability macros `MLX5_CAP_GEN`, MKC field packing macros, and mlx5 core command helpers.

Integration role:
- This is the main bridge between RDMA verbs MR/MW APIs and mlx5 hardware mkeys.
- It delegates dynamic translation loading/revocation to UMR/ODP helpers in other files, especially for ODP and dmabuf cases.
- It also owns bookkeeping shared with ODP (`odp_mkeys` xarray, usecounts), FRMR pools, data-direct lists, and integrity-signature state.

Risks:
- Concurrency is intricate: ODP and dmabuf revocation paths mix refcounts, xarrays, `umem_mutex`, `dma_resv_lock`, and async page-fault activity.
- Access-mode-specific invariants are easy to violate; e.g. `populate` is rejected for ODP/KSM, data-direct uses special PD and crossing mkeys, PH normalization swaps `0` and `MLX5_IB_NO_PH`.
- Re-registration has multiple fast/slow paths and special exclusions (`data_direct`, dmabuf, ODP, TPH-tagged pool MRs); regressions here could leak umem references or break reg_pages accounting.
- Integrity MRs compose several nested resources (`psv`, `klm_mr`, `mtt_mr`, `sig_mrs` xarray), so teardown ordering matters.

Study notes:
- Start with `mlx5_ib_reg_user_mr()` -> `create_real_mr()` / `create_user_odp_mr()` / dmabuf variants, then read `reg_create()` and `__mlx5_ib_dereg_mr()`.
- For fast-path updates, follow `mlx5r_umr_*` calls as the actual translation programming boundary.
- The file uses “cacheable MR” to mean FRMR-pool-backed MRs that can later be repopulated via UMR.
