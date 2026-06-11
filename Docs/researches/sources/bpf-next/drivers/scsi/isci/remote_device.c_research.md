# Research: sources/bpf-next/drivers/scsi/isci/remote_device.c

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/remote_device.c`
- Purpose: implements `isci_remote_device` lifecycle, state machine, request start/complete paths, remote-node-context suspend/resume integration, abort/termination flows, and libsas `dev_found`/`dev_gone` hooks.
- Important symbols: `sci_remote_device_start_io()`, `sci_remote_device_complete_io()`, `sci_remote_device_start_task()`, `sci_remote_device_stop()`, `isci_remote_device_found()`, `isci_remote_device_gone()`, `isci_remote_device_suspend_terminate()`, `isci_remote_device_resume_from_abort()`, and `sci_remote_device_state_table`.
- State/config details: separates generic ready state from SATA/STP and SMP substates (`SCI_STP_DEV_IDLE/CMD/NCQ/...`, `SCI_SMP_DEV_IDLE/CMD`); tracks `started_request_count`, `working_request`, `not_ready_reason`, and abort-path flags; uses `kref` plus ad hoc request-counting.
- Dependencies: depends on ports (`sci_port_start_io/complete_io`, hang-detect programming), RNC logic (`remote_node_context.*`), requests (`sci_request_start/complete`, frame handlers), event decoding (`scu_event_codes.h`), libsas `domain_device`, and host wait queue / `scic_lock`.
- Integration role: this is the main policy layer between libsas devices and the SCU request/RNC machinery. It decides whether I/O is legal in current device state, handles SATA NCQ special cases, and coordinates teardown when links drop or abort/reset logic runs.
- Risks: many wait paths depend on suspend-count changes and wakeups occurring reliably; abort handling preserves and chains callbacks through `abort_resume_cb`; `working_request` is overloaded for untagged/serialized protocols; device lifetime mixes `kref`, `IDEV_ALLOCATED`, and `started_request_count`, which is easy to misuse. Some internal warnings indicate invalid-state paths are expected if sequencing slips.
- Study notes: read in three passes: construction/start/stop, I/O start/complete, then abort/suspend/resume. The SATA NCQ error path and `SCI_FAILURE_RESET_DEVICE_PARTIAL_SUCCESS` task-management flow are the unusual cases.
