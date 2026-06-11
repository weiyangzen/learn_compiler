# Research: sources/bpf-next/drivers/scsi/fnic/fnic_scsi.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_scsi.c`
Purpose: SCSI/FCP fast path and error handling: queueing commands, processing firmware completions, issuing aborts/lun resets/host resets, and cleaning up outstanding I/O.

- Important symbols: `fnic_queuecommand()`, `fnic_wq_copy_cmpl_handler()`, completion handlers for `ICMND`, `ITMF`, FLOGI registration, and firmware reset, plus EH entry points `fnic_abort_cmd()`, `fnic_device_reset()`, `fnic_eh_host_reset_handler()`, `fnic_host_reset()`, `fnic_terminate_rport_io()`.
- I/O model: each SCSI command maps to `fnic_io_req`, stored both in `fnic_priv(sc)->io_req` and `sw_copy_wq[hwq].io_req_table[tag]`; copy-WQ submission builds firmware ICMND descriptors with DMA-mapped SGL/sense data; completions release DMA resources, update stats, and call `scsi_done()`.
- Error-handling model: abort/device-reset paths convert live commands to `FNIC_IOREQ_ABTS_PENDING`, queue ITMF descriptors, wait on per-request completions, and reconcile races with normal completions via flags like `FNIC_IO_DONE`, `FNIC_IO_ABORTED`, `FNIC_DEV_RST_DONE`.
- Dependencies: blk-mq tag helpers, FC transport `rport->dd_data`, copy-WQ descriptor helpers from `fnic_res.h`, many state/flag macros from `fnic.h`, and statistics structures from `fnic_stats.h`.
- Integration role: this is the main bridge from Linux SCSI midlayer to FNIC firmware ABI. It also coordinates with FDLS target discovery through `tport` state and remote-port termination.
- Risks: highest concurrency complexity in the subset. There are multiple lock domains (`fnic_lock`, per-hwq `wq_copy_lock`), asynchronous completions, timeout waits, and shared ownership of `io_req`/`sc`. State/flag correctness is critical, and many paths intentionally tolerate late completions.
- Study notes: trace one normal command through `fnic_queuecommand()` -> `fnic_queue_wq_copy_desc()` -> `fnic_fcpio_icmnd_cmpl_handler()`, then separately study abort/reset flows. The visible code uses tag tables and flags heavily; understanding those is prerequisite to safe modification.
