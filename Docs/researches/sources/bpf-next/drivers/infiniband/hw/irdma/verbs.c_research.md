# Research: sources/bpf-next/drivers/infiniband/hw/irdma/verbs.c

Source group: `group-001994-20cb045b776d`
Grouped report: `Docs/researches/groups/group-001994-20cb045b776d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/verbs.c`
- Purpose: main IB verbs implementation for `irdma`, covering device registration, user context/mmap ABI, PD/CQ/QP/SRQ/AH/MR/MW lifecycle, CQ polling, posting WRs, QP state transitions, multicast, and hardware stats exposure.
- Important symbols/configuration:
  - Device ops tables: `irdma_dev_ops`, `irdma_roce_dev_ops`, `irdma_iw_dev_ops`, plus Gen1/Gen3 overlays.
  - ABI/context: `irdma_alloc_ucontext()`, `irdma_mmap()`, `irdma_user_mmap_entry_insert()`, legacy-vs-modern uABI handling and push-page mmap setup.
  - QP/CQ/SRQ paths: `irdma_create_qp()`, `irdma_destroy_qp()`, `irdma_modify_qp()`, `irdma_modify_qp_roce()`, `irdma_create_cq()`, `irdma_resize_cq()`, `irdma_create_srq()`.
  - Memory registration: `irdma_reg_user_mr()`, `irdma_reg_user_mr_dmabuf()`, `irdma_rereg_user_mr()`, `irdma_dereg_mr()`, stag helpers, PBLE setup helpers.
  - AH/mcast: `irdma_setup_ah()`, `irdma_create_hw_ah()`, AH cache via `irdma_ah_exists()`, `irdma_attach_mcast()/detach_mcast()`.
  - Polling/posting: `irdma_post_send()`, `irdma_post_recv()`, `irdma_post_srq_recv()`, `irdma_poll_cq()`, `irdma_req_notify_cq()`.
- Dependencies/integration:
  - Sits on top of `utils.c` CQP helpers, PBLE/resource allocators, and hardware context builders (`irdma_sc_*`, `irdma_uk_*`).
  - Integrates Linux RDMA core object model, user uverbs ABI copies, `ib_umem`/dmabuf, GID/VLAN helpers, multicast/GID translation, and netdev-derived addressing.
  - Supports both iWARP and RoCE in one file, with frequent protocol- and generation-specific branches.
- Risks:
  - Error unwinding is intricate; many create paths allocate DMA, PBLEs, HW objects, and user mmap entries in stages.
  - `irdma_create_qp()` writes `rf->qp_table[qp_num] = iwqp` without a visible ordering primitive, while CQ table creation uses `smp_store_release`.
  - AH deduplication uses a cached parent copy plus refcount; correctness depends on `memcmp()` over full `ah_info` after normalizing `ah_idx`/`ah_valid`.
  - MR re-registration/dmabuf revoke paths are concurrency-sensitive; revoke intentionally invalidates HW before full deregistration.
- Study notes:
  - There are three distinct memory-registration uses sharing PBLE machinery: real MRs, plus user-provided QP/CQ/SRQ backing memory.
  - Push-page support is negotiated lazily during QP state transitions and only for supported hardware/ABI combinations.
  - CQ resize keeps old CQ buffers on `resize_list` until completions prove they are drained, then notifies hardware with resized-count bookkeeping.
