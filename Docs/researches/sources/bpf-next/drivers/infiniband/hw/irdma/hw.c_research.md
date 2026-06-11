# Research: sources/bpf-next/drivers/infiniband/hw/irdma/hw.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/hw.c`
- Purpose: central hardware control/runtime orchestration for queue creation, interrupt handling, HMC object setup, resource bitmap initialization, CQP/AEQ/CEQ/CCQ lifecycles, and several CQP-based control operations.
- Important symbols: `rsrc_limits_table` selects QP-scale profiles; `iw_hmc_obj_types[]` defines HMC creation/destruction order; `irdma_ctrl_init_hw()` / `irdma_ctrl_deinit_hw()` manage control-plane init; `irdma_rt_init_hw()` / `irdma_rt_deinit_hw()` manage runtime networking/CM resources.
- Interrupt/event flow: `irdma_process_ceq()` dispatches normal vs reserved CQ completions; `irdma_process_aeq()` handles async QP/CQ/SRQ/CQP events and drives disconnect/terminate/reset behavior; tasklets `irdma_dpc()` and `irdma_ceq_dpc()` re-enable MSI-X after draining.
- Dependencies: heavy user of `main.h` types, HMC APIs from `hmc.c`, PBLE APIs from `pble.c`, low-level `irdma_sc_*`/`irdma_cqp_*` entry points from `protos.h`, and generation-specific `irq_ops` / hardware init.
- Risks/study notes: init-state unwinding is explicit and order-sensitive; failures after partial setup rely on `init_state` transitions being exact. Event handlers mix multiple lock domains (`ce_lock`, qptable/cqtable locks, per-QP locks), so race reasoning is important. `irdma_del_hmc_objects()` checks `dev->hmc_info` counts even when passed another `hmc_info`, so shared/non-shared HMC teardown deserves scrutiny.
