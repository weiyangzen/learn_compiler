# Research: sources/bpf-next/drivers/scsi/isci/task.c

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/isci/task.c`
- Purpose: libsas-facing task and task-management implementation for the Intel `isci` SAS driver. It submits normal I/O, builds/sends TMFs, handles abort/reset flows, and completes TMF requests coming back from SCI core.
- Important symbols: `isci_task_execute_task()`, `isci_task_execute_tmf()`, `isci_task_abort_task()`, `isci_task_lu_reset()`, `isci_task_I_T_nexus_reset()`, `isci_task_request_complete()`, and helper `isci_task_refuse()` for synchronous failure completion back into libsas.
- Dependencies: uses `sas_task`, `domain_device`, `libsas` TMF response codes, `isci_host` / `isci_remote_device` / `isci_request`, SCI core entry points like `sci_controller_start_task()` / `sci_controller_complete_io()`, and remote-device control helpers such as `isci_remote_device_suspend_terminate()` / `resume_from_abort()`.
- Integration role: this is the SAS Domain Template side of the driver. It maps libsas operations onto isci request/tag allocation, remote-device state checks (`IDEV_IO_READY`, `IDEV_GONE`, `IDEV_IO_NCQERROR`), and host/device reset machinery.
- Risks: lock ordering is delicate (`ihost->scic_lock`, `task->task_state_lock`); multiple error paths manually free tags; several TMF ops are stubbed to `TMF_RESP_FUNC_FAILED`; `gfp_flags` is unused; `lun` is accepted by reset helpers but not copied into the visible TMF payload here.
- Study notes: abort path intentionally skips sending TMF for SMP, SATA/STP, already-complete-in-target, or gone devices; `isci_task_request_complete()` copies protocol-specific TMF response data and wakes the waiting completion; failed execute paths often report `SAS_QUEUE_FULL` to force SCSI-layer retry rather than hard failure.
