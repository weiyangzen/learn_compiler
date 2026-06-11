# Research: sources/bpf-next/drivers/scsi/libfc/fc_fcp.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_fcp.c`
- Purpose: libfc’s FCP initiator I/O path. It owns `struct fc_fcp_pkt` lifecycle, SCSI command submission, data/status handling, exchange abort/reset, timeout recovery, and final completion back into SCSI midlayer.
- Important symbols/config:
  - SRB state bits like `FC_SRB_ABORT_PENDING`, `FC_SRB_RCV_STATUS`, `FC_SRB_COMPL`, `FC_SRB_FCP_PROCESSING_TMO`.
  - Internal per-lport state in `struct fc_fcp_internal`: mempool, active packet list, queue-depth ramp tracking, `max_can_queue`.
  - Status/result codes such as `FC_COMPLETE`, `FC_DATA_UNDRUN`, `FC_TIMED_OUT`, `FC_TRANS_RESET`.
  - Recovery constants: `FC_SCSI_TM_TOV`, `FC_HOST_RESET_TIMEOUT`, `FC_CAN_QUEUE_PERIOD`, `FC_MAX_RECOV_RETRY`.
- Dependencies/integration:
  - Heavy coupling to SCSI core (`scsi_cmnd`, `Scsi_Host`, queuecommand/EH callbacks) and libfc transport ops on `lport->tt` (`fcp_cmd_send`, `elsct_send`, `ddp_setup`, `ddp_done`).
  - Uses exchange/sequence APIs such as `fc_exch_seq_send`, `fc_seq_send`, `fc_seq_exch_abort`, `fc_exch_done`.
  - Uses `fc_copy_buffer_to_sglist()` and `fc_frame_crc_check()` from sibling libfc code.
- Integration role:
  - `fc_queuecommand()` allocates an `fc_fcp_pkt`, fills request metadata, enqueues it, and starts transport send.
  - `fc_fcp_recv()` dispatches incoming frames by `r_ctl` to XFER_RDY/data/status/ABTS handling.
  - `fc_io_compl()` translates transport/FCP outcomes into Linux SCSI result codes and calls `scsi_done()`.
  - Exposes host template helpers: `fc_eh_abort`, `fc_eh_device_reset`, `fc_eh_host_reset`, `fc_sdev_init`, plus init/destroy hooks.
- Risks:
  - Concurrency is intricate: packet spinlock, queue spinlock, timers, completions, and refcounts interact in nearly every error path.
  - Recovery paths mutate packet state from timer, RX, and EH contexts; correctness depends on `FC_SRB_COMPL` and reference ownership being exact.
  - There is explicit commentary about dropping/reacquiring locks around cleanup because lower layers may sleep, which is a fragile area.
  - Queue-depth ramp up/down is driven by allocation failures and `qfull`; behavior is adaptive but coarse and host-global.
- Study notes:
  - Best trace: `fc_queuecommand()` -> `fc_fcp_pkt_send()`/`fc_fcp_cmd_send()` -> `fc_fcp_recv()` -> `fc_fcp_resp()`/`fc_fcp_recv_data()` -> `fc_fcp_complete_locked()` -> `fc_io_compl()`.
  - Recovery ladder is worth reading separately: timeout -> `fc_fcp_rec()` -> `fc_fcp_rec_resp()` -> `fc_fcp_srr()` or retry/abort.
  - DDP is opportunistic: enabled for reads when LRO/DDP hooks exist, and forcibly torn down on fallback/error.
