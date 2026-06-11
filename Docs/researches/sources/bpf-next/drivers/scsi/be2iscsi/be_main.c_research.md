# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_main.c

Source group: `group-003181-136186e18407`
Grouped report: `Docs/researches/groups/group-003181-136186e18407_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_main.c`
This is the main BE2/BE3/Skyhawk-R iSCSI HBA driver implementation: PCI probe/remove, SCSI transport wiring, queue/memory bring-up, interrupt handling, task submission/completion, error recovery, boot-target work, and port re-enable/disable flows.

- Important entry points:
  `beiscsi_dev_probe`, `beiscsi_remove`, `beiscsi_enable_port`, `beiscsi_disable_port`, `beiscsi_module_init`, `beiscsi_module_exit`.
  The SCSI/iSCSI integration is exposed through `beiscsi_sht` and `beiscsi_iscsi_transport`.
- Runtime configuration:
  module params `be_iopoll_budget`, `be_max_phys_size`, `enable_msix`; sysfs attrs are generated via macros around `beiscsi_log_enable` plus driver/fw/session/port info attributes.
- Core resource model:
  `beiscsi_get_params` derives controller capacities from FW config.
  `beiscsi_find_mem_req`/`beiscsi_alloc_mem` size and allocate DMA-backed memory for WRBs, SGLs, template headers, and async PDU rings.
  `beiscsi_init_wrb_handle`, `beiscsi_init_sgl_handle`, `hba_setup_cid_tbls`, `hwi_init_async_pdu_ctx` build the in-memory handle/ring maps the rest of the driver depends on.
- Queue/interrupt path:
  `beiscsi_create_eqs`, `beiscsi_create_cqs`, `be_mcc_queues_create`, `beiscsi_create_wrb_rings`, `beiscsi_create_def_hdr/data` create firmware-visible rings.
  `be_isr`, `be_isr_msix`, `be_isr_mcc`, `be_iopoll`, `beiscsi_process_cq`, and `beiscsi_process_mcc_cq` implement split IO-vs-management completion handling with irq-poll for IO.
- Task lifecycle:
  `beiscsi_alloc_pdu` allocates BHS/WRB/SGL resources and encodes ITT from WRB/SGL indices.
  `beiscsi_task_xmit` dispatches to `beiscsi_iotask`, `beiscsi_iotask_v2`, or `beiscsi_mtask`.
  Completion paths are split across `hwi_complete_cmd`, `be_complete_io`, `be_complete_logout`, `be_complete_tmf`, `be_complete_nopin_resp`, and async PDU gather/forward helpers.
- Error handling:
  `beiscsi_eh_abort` and `beiscsi_eh_device_reset` invalidate ICDs through management firmware commands before delegating to libiscsi recovery.
  EEH/AER flows are handled by `beiscsi_eeh_err_detected`, `beiscsi_eeh_reset`, `beiscsi_eeh_resume`.
  Health monitoring uses `beiscsi_hw_health_check`, `beiscsi_hw_tpe_check`, `beiscsi_recover_port`.
- External dependencies visible here:
  heavy use of libiscsi/libtransport (`iscsi_*`, `__iscsi_complete_pdu`, `iscsi_host_alloc`, `iscsi_host_add`), Linux PCI/DMA/IRQ APIs, and local firmware/control helpers from `be_mgmt.h`, `be_cmds.h`, `be_iscsi.h`.
- Integration role:
  this file is the orchestration layer between OS-facing SCSI/iSCSI abstractions and firmware-facing WRB/CQ/EQ/MCC command machinery.
- Risks and study notes:
  concurrency is central: session `back_lock`/`frwd_lock`, WRB/SGL spinlocks, and async PDU list state all guard against task teardown races.
  `beiscsi_init_irqs()` cleanup appears suspicious: the `free_msix_irqs` loop uses `pci_irq_vector(pcidev, i)` while iterating `j`, which looks like a vector-index bug during partial rollback.
  `beiscsi_hw_health_check()` calls `beiscsi_detect_ue(phba)` twice in succession, which is at least redundant and worth tracing.
  There are many BE2/BE3 vs v2/SKH field-layout forks; studying `adapter_get_sol_cqe`, `hwi_write_sgl[_v2]`, and `beiscsi_mtask` is the fastest way to understand hardware-generation differences.
