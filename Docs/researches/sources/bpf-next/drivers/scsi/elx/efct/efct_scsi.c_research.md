# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.c

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_scsi.c`
Purpose: target-side SCSI/FCP execution layer sitting between unsolicited frame parsing/LIO logic and the hardware WQE layer. It owns command dispatch, pending-queue arbitration, SGL construction, FCP response formatting, BLS/TMF responses, and IO completion translation.

Important symbols/configuration:
- `efct_scsi_io_alloc()/free()` bind `efct_io` objects to nodes and maintain active-IO lists.
- `efct_target_io_cb()` translates WCQE status/ext-status into `enum efct_scsi_io_status`, handles auto-response completion flags, and calls saved target callback.
- `efct_scsi_io_dispatch()`, `efct_scsi_io_dispatch_abort()`, `efct_scsi_check_pending()`, `efct_scsi_dispatch_pending()` manage ordering when hardware XRIs are scarce.
- `efct_scsi_xfer_data()` prepares `iparam.fcp_tgt`, residual handling, WQ steering, auto-good-response policy, and statistics before dispatch.
- Public send helpers: `efct_scsi_send_rd_data()`, `efct_scsi_recv_wr_data()`, `efct_scsi_send_resp()`, `efct_scsi_send_tmf_resp()`.
- Abort/BLS helpers: `efct_scsi_tgt_abort_io()`, `efct_target_abort_cb()`, `efct_target_send_bls_resp()`, `efct_bls_send_rjt()`.

Dependencies:
- Uses `efct_hw_io_*` send/abort primitives and WQE builders through `efct_hw.c`.
- Higher-level callbacks come from LIO target code and unsolicited TMF/BLS handling.
- Updates xport FCP statistics stored in `struct efct_xport`.

Integration role:
- Central execution router for target IOs: it decides when an `efct_io` gets a scarce `efct_hw_io`, formats hardware parameters, and normalizes completion semantics back upward.

Risks:
- Pending-queue recursion and abort ordering are subtle; correctness depends on `io_pending_recursing`, list discipline, and async fallback callback via mailbox NOP.
- Residual trimming mutates the caller’s SGL lengths in place for overruns.
- `enable_tsend_auto_resp()` and `enable_treceive_auto_resp()` are compile-time macros, so response behavior is hard-coded here.

Study notes:
- Distinguish “software IO pending because no HW IO” from “hardware WQ pending because no WQ slot”; both queues exist.
- The abort path is special because it usually dispatches without allocating a new HW IO.
