# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dev.c

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dev.c`
- Purpose: central device lifecycle and hardware-control implementation for the `qed` PF/VF driver. It owns early hardware discovery, firmware/MCP handshakes, resource sizing/allocation, QM setup, LLH filter management, doorbell recovery, bandwidth/WFQ/coalescing knobs, and shutdown/recovery paths.
- Important symbols/configuration:
  - Doorbell recovery: `qed_db_recovery_add/del/execute`, `struct qed_db_recovery_entry`, per-`hwfn` `db_recovery_info`, `wmb()` around doorbell writes, VF short-circuit.
  - LLH/NIG filtering: `qed_llh_*` family, `struct qed_llh_info`, shadow tables with refcounts, MAC/protocol filter programming via `qed_llh_access_filter()`, engine affinity in CMT via `qed_llh_set_ppfid_affinity()` / `qed_llh_set_roce_affinity()`.
  - QM/resource model: `qed_init_qm_*`, `qed_alloc_qm_data()`, `qed_qm_reconf()`, PQ/VPORT/RL counts derived from personality flags (`PQ_FLAGS_*`) and MFW resource allocations.
  - Device lifecycle: `qed_hw_prepare()`, `qed_hw_init()`, `qed_hw_stop()`, `qed_hw_remove()`, `qed_resc_alloc/free/setup()`, `qed_final_cleanup()`.
  - Hardware/runtime tuning: `qed_hw_init_pf_doorbell_bar()` for DPI/EDPM sizing, `qed_set_[rt]xq_coalesce()`, `qed_configure_pf_[min|max]_bandwidth()`, `qed_configure_vport_wfq()`.
- Dependencies:
  - Heavy internal coupling to context manager (`qed_cxt_*`), SPQ/EQ/CONSQ (`qed_sp*`, `qed_eq_*`), interrupt/IGU/PTT (`qed_int_*`, `qed_ptt_*`), MCP/firmware mailbox (`qed_mcp_*`), DMAE (`qed_dmae_*`), LL2, SR-IOV/VF flows, and protocol modules (`fcoe`, `iscsi`, `rdma`, `nvmetcp`, `ooo`).
  - Uses many HSI/register definitions from `qed_hsi.h`, `qed_iro_hsi.h`, `qed_reg_addr.h`, and personality/resource macros from `qed.h`.
- Integration role:
  - This is the driver’s orchestration layer. Other protocol modules rely on it for resource IDs, queue indices, LLH programming, PTT access, doorbell handling, and load/unload sequencing.
  - Devlink recovery and protocol bring-up eventually funnel back into these lifecycle and recovery functions.
- Risks:
  - LLH shadow state must stay consistent with hardware; add/remove refcount mismatches can silently diverge.
  - Many paths special-case PF vs VF and CMT vs single-engine; wrong assumptions here alter register ownership and affinity.
  - Resource computation is constrained by firmware responses, ILT limits, PQ granularity of 8, and personality-specific queue counts; failures degrade features like multi-TC RoCE.
  - Doorbell recovery stores caller-owned `db_data` pointers; stale memory or missed `qed_db_recovery_del()` can cause invalid replay.
  - Stop/init paths rely on precise MCP load/unload ordering and may continue after partial failures to prevent illegal DMA/host access.
- Study notes:
  - Read in order: resource discovery (`qed_get_hw_info`/`qed_hw_get_resc`) -> allocation (`qed_resc_alloc`) -> runtime init (`qed_hw_init_*`) -> stop/remove.
  - For queueing behavior, track `qed_get_pq_flags()` into `qed_init_qm_get_num_*()` and then `qed_init_qm_pq_params()`.
  - For LLH, separate shadow bookkeeping from actual register programming.
