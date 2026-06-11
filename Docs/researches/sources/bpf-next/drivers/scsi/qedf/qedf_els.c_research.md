# Research: sources/bpf-next/drivers/scsi/qedf/qedf_els.c

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_els.c`
Implements ELS and sequence-recovery flows on top of the driver’s “middle path” task mechanism: generic ELS send/completion, RRQ, ADISC, REC, SRR, sequence cleanup, and forced rport restart on timeout/reset scenarios.

- Important symbols: `qedf_initiate_els()`, `qedf_process_els_compl()`, `qedf_send_rrq()`, `qedf_send_adisc()`, `qedf_send_rec()`, `qedf_restart_rport()`, `qedf_process_seq_cleanup_compl()`, plus callback helpers `qedf_rrq_compl`, `qedf_l2_els_compl`, `qedf_srr_compl`, `qedf_rec_compl`.
- Dependencies: libfc/libfcoe ELS structures and exchange helpers (`fc_frame_alloc`, `fc_exch_recv`, `fc_rport_logoff/login/create`), command-manager allocation/release from `qedf_io.c`, and firmware task initializers via `qedf_init_mp_task()`.
- Integration role: this is the driver’s recovery/control-plane engine for offloaded sessions. It translates firmware-delivered middle-path responses back into libfc frames and decides when to recover, requeue, abort, or restart a remote port.
- Risks: lifetime management is intricate: callbacks own heap-allocated `qedf_els_cb_arg`, original I/O refs are transferred across REC/SRR/RRQ flows, and timeout paths sometimes invoke callbacks directly instead of via completion handlers. `qedf_requeue_io_req()` always returns `false`, so callers cannot observe success from the return value. Some recovery branches depend on `orig_io_req->task` fields still being valid.
- Study notes: follow the tape-device recovery path in order: warning CQE -> `qedf_send_rec()` -> REC response decides between requeue, sequence cleanup, or SRR -> possible ABTS fallback. That is the most complex control flow in this subset.
