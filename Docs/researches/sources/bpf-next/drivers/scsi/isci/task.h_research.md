# Research: sources/bpf-next/drivers/scsi/isci/task.h

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/isci/task.h`
- Purpose: public task/TMF interface for `isci`, plus the local TMF object definition shared with request-construction/completion code.
- Important symbols: `ISCI_TERMINATION_TIMEOUT_MSEC`, `enum isci_tmf_function_codes`, `struct isci_tmf`, and declarations for libsas entry points such as `isci_task_execute_task()`, `isci_task_abort_task()`, `isci_task_lu_reset()`, and `isci_task_request_complete()`.
- Dependencies: pulls in `<scsi/sas_ata.h>` and `host.h`; `struct isci_tmf` embeds protocol response storage as either `ssp_response_iu`, `dev_to_host_fis`, or raw SSP response bytes.
- Integration role: provides the ABI between task code and lower request code, especially for TMF construction helpers that need IO tag, protocol, completion pointer, and response buffer layout.
- Risks: header declares accessor helpers (`isci_task_ssp_request_get_*`) whose implementations are not shown here; `struct isci_tmf`’s response union must stay layout-compatible with request completion copy logic.
- Study notes: `isci_print_tmf()` is the main debug formatter and shows the SATA vs SSP split clearly; TMF function codes directly alias libsas `TMF_ABORT_TASK` and `TMF_LU_RESET`.
