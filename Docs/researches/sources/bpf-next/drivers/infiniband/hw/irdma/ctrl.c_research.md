# Research: sources/bpf-next/drivers/infiniband/hw/irdma/ctrl.c

Source group: `group-001991-cf42bcf20194`
Grouped report: `Docs/researches/groups/group-001991-cf42bcf20194_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/ctrl.c`
- Purpose: central shared-control implementation for the IRDMA driver. It initializes and programs hardware-facing objects (VSI, PD, QP, SRQ, CQ, CEQ, AEQ, CQP), builds CQP/QP WQEs, manages HMC/FPM resource layout, handles stats collection, and translates async/error events into QP state transitions and terminate traffic.
- Important symbols/configuration:
  - QoS/VSI flow: `irdma_set_qos_info`, `irdma_change_l2params`, `irdma_sc_suspend_resume_qps`, `irdma_qp_add_qos`, `irdma_qp_rem_qos`.
  - Object init/create/modify/destroy: `irdma_sc_qp_init/create/modify/destroy`, `irdma_sc_srq_*`, `irdma_sc_cq_*`, `irdma_sc_ceq_*`, `irdma_sc_aeq_*`, `irdma_sc_cqp_*`.
  - Host-context encoders: `irdma_sc_qp_setctx`, `irdma_sc_qp_setctx_roce_gen_2`, `irdma_sc_qp_setctx_roce_gen_3`; these pack protocol state into fixed offsets using `FIELD_PREP`.
  - Resource/HMC planning: `irdma_sc_init_iw_hmc`, `irdma_cfg_fpm_val`, `irdma_sc_parse_fpm_query_buf`, `irdma_sc_parse_fpm_commit_buf`, `cfg_fpm_value_gen_3`.
  - Completion/event handling: `irdma_sc_ccq_get_cqe_info`, `irdma_sc_get_next_aeqe`, `irdma_sc_cqp_def_cmpl_ae_handler`, `irdma_sc_cqp_cleanup_handler`.
  - Error/terminate path: `irdma_bld_terminate_hdr`, `irdma_terminate_connection`, `irdma_terminate_received`.
  - Stats: `irdma_vsi_stats_init/free`, `irdma_sc_gather_stats`, `sc_vsi_update_stats`, `irdma_update_stats`.
- Dependencies visible here:
  - Local headers: `osdep.h`, `hmc.h`, `defs.h`, `type.h`, `ws.h`, `protos.h`.
  - Linux primitives: list APIs, mutex/spinlock/atomic ops, `dma_alloc_coherent`, `readl/writel`, `dma_wmb/dma_rmb`, `ether_addr_to_u64`, `FIELD_PREP/FIELD_GET`.
  - Many external driver entry points are assumed from other files: `irdma_uk_*`, `irdma_ws_*`, `irdma_cqp_*`, `irdma_term_*`, hardware init helpers, multicast/AH helpers, vchannel helpers.
- Integration role:
  - This is the control-plane bridge between software state and firmware/hardware command queues.
  - It owns the exact binary layout of many WQEs and host contexts, so it is ABI-sensitive to firmware generations (`IRDMA_GEN_1/2/3/4` checks are everywhere).
  - `irdma_exec_cqp_cmd` is the dispatcher from generic command objects (`cqp_cmds_info`) to specific CQP builders; `irdma_process_cqp_cmd`/`irdma_process_bh` provide backlog scheduling around ring capacity.
- Risks:
  - Very high bitfield/offset sensitivity: most functions manually write 64-bit fields at hard-coded byte offsets; a wrong mask or generation branch would silently corrupt firmware commands.
  - Concurrency is subtle: CQP rings, deferred/out-of-order completions, QoS QP lists, and CCQ/AEQ consumers rely on spinlocks/mutexes plus polarity toggling.
  - Generation skew risk: RoCE/iWARP context encoders and FPM/HMC planners diverge substantially between GEN1/2 and GEN3+.
  - Error handling is mixed: some paths poll registers, some poll CCQ, some defer completion; callers need to match the right completion model.
  - Resource-sizing loops in `irdma_cfg_fpm_val` and GEN3 local-memory fitting logic can degrade resources aggressively; behavior depends on firmware-reported limits.
- Study notes:
  - Start with the CQP lifecycle: `irdma_sc_cqp_init` -> `irdma_sc_cqp_create` -> `irdma_sc_cqp_get_next_send_wqe_idx`/`irdma_sc_cqp_post_sq` -> `irdma_sc_ccq_get_cqe_info`.
  - Then trace one object family end-to-end, e.g. QP: init, context packing, create/modify/destroy, flush, suspend/resume, terminate handling.
  - For hardware resource understanding, pair `irdma_sc_parse_fpm_query_buf` with `irdma_sc_cfg_iw_fpm`; those define how firmware-advertised capacity becomes committed HMC layout.
  - The terminate/error logic is protocol-specific and worth reading with the constants from `defs.h`; it reconstructs DDP/RDMA/MPA context from captured packet bytes.
