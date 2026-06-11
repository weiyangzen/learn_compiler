# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.c

Source group: `group-003282-a908f7cdf414`
Grouped report: `Docs/researches/groups/group-003282-a908f7cdf414_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_hipd.c`

- Purpose: main host-independent driver core. It owns chip discovery metadata, register programming, firmware/script integration, queue management, interrupt handling, negotiation, task recovery, residual computation, and DMA/CCB/LCB lifecycle.
- Important symbols/configuration:
  - Core startup/reset/attach: `sym_chip_reset`, `sym_soft_reset`, `sym_reset_scsi_bus`, `sym_prepare_setting`, `sym_start_up`, `sym_hcb_attach`, `sym_hcb_free`.
  - Interrupt/error path: `sym_interrupt`, `sym_int_ma`, `sym_int_par`, `sym_int_sir`, `sym_int_sto`, `sym_int_udc`, `sym_int_sbmc`, `sym_log_hard_error`, `sym_dump_registers`.
  - Queueing/completion: `sym_put_start_queue`, `sym_wakeup_done`, `sym_queue_scsiio`, `sym_complete_ok`, `sym_complete_error`, `sym_flush_busy_queue`, `sym_flush_comp_queue`.
  - Resource management: `sym_get_ccb`, `sym_free_ccb`, `sym_alloc_ccb`, `sym_alloc_lcb`, `sym_alloc_lcb_tags`, `sym_free_lcb`, `sym_ccb_from_dsa`.
  - Negotiation/state: `sym_prepare_nego`, `sym_sync_nego*`, `sym_wide_nego*`, `sym_ppr_nego*`, `sym_settrans`, `sym_setsync`, `sym_setwide`, `sym_setpprot`, `sym_check_goals`.
  - Recovery helpers: `sym_sir_bad_scsi_status`, `sym_sir_task_recovery`, `sym_clear_tasks`, `sym_abort_scsiio`, `sym_reset_scsi_target`.
  - Data-pointer/residual logic: `sym_int_ma`, `sym_modify_dp`, `sym_evaluate_dp`, `sym_compute_residual`.
  - Hardware description: `sym_dev_table`, `sym_lookup_chip_table`; optional `sym_lookup_dmap`/`sym_update_dmap_regs` under 64-bit segmented DMA mode.
- Dependencies/integration:
  - Consumes Linux glue services (`sym_xpt_done`, `sym_xpt_async_bus_reset`, `sym_log_bus_error`) and firmware images/labels from `sym_fw*.h`.
  - Heavily depends on driver-private structs/macros from included headers: register accessors (`OUTB`, `INL`, etc.), feature flags (`FE_*`), host/ccb/tcb/lcb layouts, SCSI message/status constants, queue primitives.
  - Script labels are a hard ABI: many restart/error paths jump directly to `SCRIPTA_BA/SCRIPTB_BA(...)`.
- Risks:
  - Very high hardware-coupled complexity. Correctness depends on precise synchronization between DMA-visible data structures, script addresses, and host-side recovery logic.
  - Residual and MODIFY DATA POINTER handling are intentionally intricate; comments admit the residual model is difficult and only approximate under some error paths.
  - Interrupt recovery logic depends on identifying whether DSP lies inside “critical paths”; mistakes here can lose queue state and force resets.
  - Numerous chip- and revision-specific workarounds exist (clocking, parity, FIFO, C1010/896/875 quirks, PCI cache/parity behavior). Changes require per-chip awareness.
  - Allocation/free paths span normal memory and DMA memory with hashed DSA lookup tables; partial failures in attach rely on outer cleanup.
- Study notes:
  - Read in layers:
    1. `sym_dev_table`/`sym_prepare_setting()` for hardware capability model.
    2. `sym_hcb_attach()` + `sym_start_up()` for memory layout, script loading, and register programming.
    3. `sym_queue_scsiio()`/`sym_put_start_queue()` for the submission path.
    4. `sym_interrupt()` + `sym_int_sir()` for steady-state execution.
    5. Negotiation and phase-mismatch helpers last; they are the most detail-dense.
  - The central design idea is split responsibility: SCRIPTS handles the fast path on the chip, while C code handles policy, recovery, and patching/restart decisions.
