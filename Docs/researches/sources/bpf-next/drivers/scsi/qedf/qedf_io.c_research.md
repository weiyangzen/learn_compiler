# Research: sources/bpf-next/drivers/scsi/qedf/qedf_io.c

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_io.c`
Implements the main I/O engine: command pool allocation, SG mapping, task initialization, queuecommand path, normal SCSI completion, error/warning CQE handling, ABTS/cleanup/TMF flows, unsolicited frame delivery, and middle-path buffer management.

- Important symbols: allocation/lifetime core `qedf_cmd_mgr_alloc/free`, `qedf_alloc_cmd`, `qedf_release_cmd`; submission path `qedf_post_io_req`, `qedf_queuecommand`; completion/error path `qedf_scsi_completion`, `qedf_scsi_done`, `qedf_process_warning_compl`, `qedf_process_error_detect`, `qedf_process_abts_compl`, `qedf_process_cleanup_compl`, `qedf_process_tmf_compl`, `qedf_process_unsol_compl`; recovery helpers `qedf_initiate_abts`, `qedf_initiate_cleanup`, `qedf_flush_active_ios`, `qedf_execute_tmf`; middle-path helpers `qedf_init_mp_req`, `qedf_init_mp_task`; task builders `qedf_init_task`, `qedf_build_fcp_cmnd`.
- Dependencies: SCSI DMA mapping/unmapping, libfc host/rport types, QED firmware task init helpers (`init_initiator_*_fcoe_task`), workqueues/completions, and HSI types from `qedf_hsi.h`.
- Integration role: this is the operational center of the driver. It converts SCSI commands into firmware SQEs, tracks task IDs and resources, decodes CQEs back into SCSI/libfc events, and coordinates all abort/cleanup/reset escalation.
- Risks: concurrency/lifetime complexity is very high. The same `qedf_ioreq` object transitions through normal I/O, ABTS, cleanup, RRQ, and timeout work; correctness depends on matching `kref_get/put`, flag tests, and work cancellation. `qedf_release_cmd()` decrements `fcport->num_active_ios` and clears ownership late, so stale pointers during racing completions are a concern. Flush paths iterate the full task array while mixing command-manager lock, rport lock, and async work cancellation.
- Study notes: read in this order: `qedf_alloc_cmd()` -> `qedf_post_io_req()` -> `qedf_scsi_completion()` -> `qedf_release_cmd()`. Then study exceptional flows: warning/error CQE -> ABTS -> RRQ or cleanup -> flush/TMF. The comments with IDs `001`-`004` mark important refcount transitions.
