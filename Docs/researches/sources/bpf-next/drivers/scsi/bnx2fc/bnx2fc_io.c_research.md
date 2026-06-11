# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_io.c

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_io.c`
Purpose: core FCoE I/O manager for `bnx2fc`, covering command object lifecycle, SCSI queueing, timeout/error recovery, task management, ABTS/CLEANUP/sequence-recovery, DMA SG mapping, and completion parsing.

Important symbols/configuration: `bnx2fc_cmd_mgr_alloc/free`, `bnx2fc_cmd_alloc`, `bnx2fc_elstm_alloc`, `bnx2fc_cmd_release`, `bnx2fc_cmd_timeout`, `bnx2fc_eh_abort`, `bnx2fc_initiate_tmf/abts/cleanup/seq_cleanup`, `bnx2fc_post_io_req`, `bnx2fc_process_*_compl`, `bnx2fc_map_sg`, `bnx2fc_parse_fcp_rsp`. State is driven by many `BNX2FC_FLAG_*` bits plus queue-membership booleans like `on_active_queue`, `on_tmf_queue`, `wait_for_*`.

Dependencies: `bnx2fc.h`, libfc/FCoE types (`fc_lport`, `fc_rport`, `fcp_cmnd`, FC headers), SCSI midlayer (`scsi_done`, `scsi_set_resid`, EH callbacks), Linux DMA/scatterlist/workqueue/completion/kref APIs.

Integration role: this is the bridge between SCSI/libfc and firmware task contexts. It allocates XID-backed command objects, builds BD tables, initializes firmware task entries, posts SQ entries via `bnx2fc_add_2_sq`/`bnx2fc_ring_doorbell`, then retires or recovers commands from completion CQEs and timeout workers.

Risks: heavy lock/refcount/timer interaction; many paths rely on exact `kref_get/kref_put` balance and `cancel_delayed_work()` semantics. Queue ownership and `req_flags` transitions are subtle, especially around ABTS vs cleanup races. `bnx2fc_parse_fcp_rsp()` assumes `sc_cmd` exists when copying sense data. There is also an odd `io_req++` after per-command allocation in `bnx2fc_cmd_mgr_alloc()` that looks useless and worth checking when studying historical bugs.

Study notes: trace one command through `queuecommand -> bnx2fc_post_io_req -> timeout/completion -> scsi_done`. Separately trace EH abort and TMF flows; most behavior is encoded in flag transitions rather than explicit state enums.
