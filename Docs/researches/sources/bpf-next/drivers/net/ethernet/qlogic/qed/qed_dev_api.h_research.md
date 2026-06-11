# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dev_api.h

Source group: `group-002616-2da2075070a0`
Grouped report: `Docs/researches/groups/group-002616-2da2075070a0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dev_api.h`
- Purpose: exported internal driver API for device/resource management, PTT access, DMAE, queue/vport/resource translation, LLH filter operations, cleanup, coalescing, and doorbell recovery.
- Important symbols/configuration:
  - Driver load/init parameters: `struct qed_drv_load_params`, `struct qed_hw_init_params`, `enum qed_override_force_load`.
  - Lifecycle entry points: `qed_init_struct()`, `qed_resc_alloc/free/setup()`, `qed_hw_prepare/init/stop/remove()`, fastpath-only stop/start.
  - Access primitives: `qed_ptt_acquire[_context]()` / `qed_ptt_release()`, DMAE helpers, `qed_chain_alloc/free()`.
  - Resource translation helpers: `qed_fw_l2_queue()`, `qed_fw_vport()`, `qed_fw_rss_eng()`.
  - LLH control API: engine affinity, MAC/protocol filter add/remove.
  - Recovery/tuning API: `qed_final_cleanup()`, `qed_set_queue_coalesce()`, `qed_db_recovery_add/del()`.
- Dependencies:
  - Pulls in `qed_if.h`, `qed_chain.h`, `qed_int.h`, and kernel types; consumers need core `qed` structs and enums from the broader driver headers.
- Integration role:
  - Declares the contract consumed by sibling protocol modules such as FCoE, LL2, RDMA, VF support, and possibly upper-layer clients through `qed_if`.
  - Encodes which parts of `qed_dev.c` are intended as reusable service surfaces rather than local helpers.
- Risks:
  - Several APIs require strict acquire/release or blocking-context discipline (`qed_ptt_acquire_context`, coalescing, cleanup).
  - Some comments expose hardware coupling, e.g. coalescing range granularity and non-unique doorbell addresses.
- Study notes:
  - This header is the best index of the device-management surface area; map each prototype back to `qed_dev.c` when tracing behavior.
