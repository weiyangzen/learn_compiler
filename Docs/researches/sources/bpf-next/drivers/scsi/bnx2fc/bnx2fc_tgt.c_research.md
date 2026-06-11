# Research: sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_tgt.c

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_tgt.c`
Purpose: target/session management for `bnx2fc`: session offload/enable/upload/destroy, connection-id allocation, per-target queue resource allocation, and flushing outstanding I/O during teardown.

Important symbols/configuration: `bnx2fc_offload_session`, `bnx2fc_upload_session`, `bnx2fc_flush_active_ios`, `bnx2fc_init_tgt`, `bnx2fc_rport_event_handler`, `bnx2fc_tgt_lookup`, `bnx2fc_alloc_conn_id/free_conn_id`, `bnx2fc_alloc_session_resc/free_session_resc`, timer helpers `bnx2fc_ofld_wait/upld_wait`.

Dependencies: `bnx2fc.h`, libfc remote-port event model, DMA coherent allocation, wait queues/timers, HBA-wide mutex/lock discipline.

Integration role: owns the per-remote-port `bnx2fc_rport` setup and teardown around libfc `RPORT_EV_*` events. It provisions SQ/CQ/RQ/XFERQ/CONFQ/ConnDB/LCQ memory that firmware needs before I/O code can post work, and it force-drains active command/TMF/ELS/retire queues when sessions go away.

Risks: teardown is asynchronous and timer-backed; upload/offload completion loss is papered over by fake timer completions, so state bits matter. `bnx2fc_alloc_session_resc()` has many staged DMA allocations but no local unwind; callers rely on later full cleanup. `flush_active_ios()` mixes queue removal, timer cancellation, synthetic cleanup completion, and waits on `num_active_ios`, so bugs here can strand references.

Study notes: read together with `bnx2fc_io.c`; this file provides the target/session container and queues that the I/O path mutates. The libfc event handler is the main top-level control path.
