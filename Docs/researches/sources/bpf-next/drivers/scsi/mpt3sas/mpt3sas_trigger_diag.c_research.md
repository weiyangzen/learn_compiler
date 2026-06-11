# Research: sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.c`
- Purpose: implements runtime diagnostic-trigger handling for `mpt3sas`, releasing trace buffers and emitting a synthetic diagnostic-trigger event when configured trigger conditions match.
- Important symbols: `mpt3sas_trigger_master()`, `..._event()`, `..._scsi()`, and `..._mpi()` evaluate configured trigger tables; `mpt3sas_process_trigger_data()` records release metadata and invokes `_mpt3sas_raise_sigio()`; `_mpt3sas_raise_sigio()` packages a fake `MPI3_EVENT_DIAGNOSTIC_TRIGGER_FIRED` event into the driver event log.
- Dependencies: trigger configuration/state stored on `struct MPT3SAS_ADAPTER` (`diag_trigger_*`, `diag_buffer_status`, `htb_rel`, `diag_trigger_lock`), plus helper hooks like `mpt3sas_send_diag_release()`, `mpt3sas_send_trigger_data_event()`, and `mpt3sas_ctl_add_to_event_log()`.
- Integration role: sits between low-level error/event paths and the diag-buffer/event-log subsystem; it converts internal faults or matched SCSI/MPI/event conditions into a user-visible diagnostic release reason.
- Risks: `mpt3sas_process_trigger_data()` computes `trig_data` from `event_data` before the later null-check, so a null caller would fault. In `mpt3sas_trigger_event()`, the `MPI2_EVENT_LOG_ENTRY_ADDED` qualifier-match path sets `found_match` but skips `diag_trigger_active`, allowing duplicate trigger emission races.
- Study notes: the control flow is intentionally conservative: no trigger fires unless the trace buffer is registered, unreleased, and no other trigger is active.
