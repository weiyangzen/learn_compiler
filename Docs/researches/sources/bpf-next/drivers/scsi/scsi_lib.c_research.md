# Research: sources/bpf-next/drivers/scsi/scsi_lib.c

Source group: `group-003273-1344a58edbe2`
Grouped report: `Docs/researches/groups/group-003273-1344a58edbe2_research.md`

## `sources/bpf-next/drivers/scsi/scsi_lib.c`
- Purpose: core SCSI queueing library for blk-mq: request allocation/preparation, dispatch, completion, retries/requeue, scatterlist setup, state transitions, quiesce/block APIs, event emission, passthrough helpers, and common utility commands.
- Important symbols: blk-mq ops `scsi_mq_ops` / `scsi_mq_ops_no_commit`; request lifecycle `scsi_alloc_request()`, `scsi_prepare_cmd()`, `scsi_dispatch_cmd()`, `scsi_complete()`, `scsi_done()`, `scsi_io_completion()`; passthrough execution `scsi_execute_cmd()`; SG handling `scsi_alloc_sgtables()` / `scsi_free_sgtables()`; state helpers like `scsi_device_set_state()`, `scsi_device_quiesce()`, `scsi_host_block()`, `scsi_target_unblock()`.
- Dependencies: ties together block layer, `scsi_error.c` (`scsi_timeout`, `scsi_decide_disposition`, EH helpers), device handlers (`prep_fn`, attached handler data), debugfs request display (`scsi_show_rq()`), and transport/device metadata such as VPD pages.
- Integration role: this is the mid-layer’s execution center. Normal I/O enters via blk-mq `queue_rq`, gets converted into `scsi_cmnd`, sent to the LLDD, and later completes through SCSI disposition logic. It also exports many helper APIs used by upper drivers and LLDDs.
- Risks: fairness/blocking behavior is spread across host, target, device, and budget tokens; completion paths split between `scsi_complete()` and `scsi_io_completion()` with different retry semantics; queue quiesce/unquiesce correctness depends on `state_mutex`, `queue_stopped`, RCU barriers, and careful host/target busy accounting.
- Study notes: three useful threads to follow are `scsi_queue_rq()` for dispatch admission control, `scsi_execute_cmd()` for synchronous internal commands, and the device state model in `scsi_device_set_state()`. The VPD helpers (`scsi_vpd_lun_id()`, `scsi_vpd_lun_serial()`, `scsi_vpd_tpg_id()`) are also visible utility surfaces, not just internal plumbing.
