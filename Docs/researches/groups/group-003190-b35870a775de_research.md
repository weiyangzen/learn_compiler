## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_io.c`
Purpose: core FCoE I/O manager for `bnx2fc`, covering command object lifecycle, SCSI queueing, timeout/error recovery, task management, ABTS/CLEANUP/sequence-recovery, DMA SG mapping, and completion parsing.

Important symbols/configuration: `bnx2fc_cmd_mgr_alloc/free`, `bnx2fc_cmd_alloc`, `bnx2fc_elstm_alloc`, `bnx2fc_cmd_release`, `bnx2fc_cmd_timeout`, `bnx2fc_eh_abort`, `bnx2fc_initiate_tmf/abts/cleanup/seq_cleanup`, `bnx2fc_post_io_req`, `bnx2fc_process_*_compl`, `bnx2fc_map_sg`, `bnx2fc_parse_fcp_rsp`. State is driven by many `BNX2FC_FLAG_*` bits plus queue-membership booleans like `on_active_queue`, `on_tmf_queue`, `wait_for_*`.

Dependencies: `bnx2fc.h`, libfc/FCoE types (`fc_lport`, `fc_rport`, `fcp_cmnd`, FC headers), SCSI midlayer (`scsi_done`, `scsi_set_resid`, EH callbacks), Linux DMA/scatterlist/workqueue/completion/kref APIs.

Integration role: this is the bridge between SCSI/libfc and firmware task contexts. It allocates XID-backed command objects, builds BD tables, initializes firmware task entries, posts SQ entries via `bnx2fc_add_2_sq`/`bnx2fc_ring_doorbell`, then retires or recovers commands from completion CQEs and timeout workers.

Risks: heavy lock/refcount/timer interaction; many paths rely on exact `kref_get/kref_put` balance and `cancel_delayed_work()` semantics. Queue ownership and `req_flags` transitions are subtle, especially around ABTS vs cleanup races. `bnx2fc_parse_fcp_rsp()` assumes `sc_cmd` exists when copying sense data. There is also an odd `io_req++` after per-command allocation in `bnx2fc_cmd_mgr_alloc()` that looks useless and worth checking when studying historical bugs.

Study notes: trace one command through `queuecommand -> bnx2fc_post_io_req -> timeout/completion -> scsi_done`. Separately trace EH abort and TMF flows; most behavior is encoded in flag transitions rather than explicit state enums.

## `sources/bpf-next/drivers/scsi/bnx2fc/bnx2fc_tgt.c`
Purpose: target/session management for `bnx2fc`: session offload/enable/upload/destroy, connection-id allocation, per-target queue resource allocation, and flushing outstanding I/O during teardown.

Important symbols/configuration: `bnx2fc_offload_session`, `bnx2fc_upload_session`, `bnx2fc_flush_active_ios`, `bnx2fc_init_tgt`, `bnx2fc_rport_event_handler`, `bnx2fc_tgt_lookup`, `bnx2fc_alloc_conn_id/free_conn_id`, `bnx2fc_alloc_session_resc/free_session_resc`, timer helpers `bnx2fc_ofld_wait/upld_wait`.

Dependencies: `bnx2fc.h`, libfc remote-port event model, DMA coherent allocation, wait queues/timers, HBA-wide mutex/lock discipline.

Integration role: owns the per-remote-port `bnx2fc_rport` setup and teardown around libfc `RPORT_EV_*` events. It provisions SQ/CQ/RQ/XFERQ/CONFQ/ConnDB/LCQ memory that firmware needs before I/O code can post work, and it force-drains active command/TMF/ELS/retire queues when sessions go away.

Risks: teardown is asynchronous and timer-backed; upload/offload completion loss is papered over by fake timer completions, so state bits matter. `bnx2fc_alloc_session_resc()` has many staged DMA allocations but no local unwind; callers rely on later full cleanup. `flush_active_ios()` mixes queue removal, timer cancellation, synthetic cleanup completion, and waits on `num_active_ios`, so bugs here can strand references.

Study notes: read together with `bnx2fc_io.c`; this file provides the target/session container and queues that the I/O path mutates. The libfc event handler is the main top-level control path.

## `sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_constants.h`
Purpose: hardware/software interface constants for NetXtreme II iSCSI offload firmware.

Important symbols/configuration: opcodes (`ISCSI_KWQE_OPCODE_*`, `ISCSI_KCQE_OPCODE_*`, cleanup opcodes), task types (`ISCSI_TASK_TYPE_*`), completion status/error codes (`ISCSI_KCQE_COMPLETION_STATUS_*`), queue doorbell sizes (`ISCSI_*_DB_SIZE`), page-size codes, protocol sizes, and `B577XX_ISCSI_CONNECTION_TYPE`.

Dependencies: consumed by `57xx_iscsi_hsi.h` structure layouts and the driver implementation in `bnx2i_hwi.c`/other transport code.

Integration role: defines the numeric ABI shared with firmware/CNIC. These values drive KWQE/KCQE formatting, error classification, and queue-page-table offsets, especially for 57710-class devices.

Risks: these constants are ABI, so numeric drift breaks firmware interaction. Error/status values are reused in recovery logic; misclassification can change whether the driver logs warnings vs tears down sessions.

Study notes: keep this file open while reading `bnx2i_hwi.c`; many switch statements are keyed directly by these values.

## `sources/bpf-next/drivers/scsi/bnx2i/57xx_iscsi_hsi.h`
Purpose: packed HSI structure definitions for iSCSI offload requests, responses, KCQEs, KWQEs, BDs, and queue doorbell-related records.

Important symbols/configuration: `struct iscsi_bd`, request/response structs for login/logout/text/TMF/SCSI/NOP/cleanup, `union iscsi_request`, `union iscsi_response`, `struct iscsi_kcqe`, `struct iscsi_kwqe_*`, and many bitfield mask/shift macros embedded beside fields.

Dependencies: endian-conditional layout via `__BIG_ENDIAN`/`__LITTLE_ENDIAN`, protocol constants from `57xx_iscsi_constants.h`, Linux fixed-width integer types.

Integration role: this is the binary contract between driver and firmware. Driver code in `bnx2i_hwi.c` writes these structures directly into DMA queues and interprets CQE memory by casting queue entries to these types.

Risks: layout correctness is critical. The code depends on exact field order, endian branches, and inline mask/shift definitions. Any compiler/layout mismatch or misuse of CPU endianness conversions would corrupt on-wire/on-firmware semantics.

Study notes: treat this as ABI documentation, not ordinary C modeling. Focus on which structs are SQ WQEs, which are CQEs, and which fields are host-endian vs firmware-defined raw values.

## `sources/bpf-next/drivers/scsi/bnx2i/Kconfig`
Purpose: Kconfig entry for building the `bnx2i` iSCSI offload driver.

Important symbols/configuration: `config SCSI_BNX2_ISCSI`, `tristate`, dependencies on `NET` and `PCI`, and selects for `SCSI_ISCSI_ATTRS`, `NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, `CNIC`.

Dependencies: kernel config system and the CNIC/Broadcom networking stack.

Integration role: gates whether the driver and its transport registration code are compiled and linked.

Risks: the hard `select CNIC` shows tight coupling to the CNIC offload framework; this is not a standalone software iSCSI initiator.

Study notes: minimal file, but it explains the module’s placement: SCSI transport frontend on top of Broadcom/QLogic offload networking.

## `sources/bpf-next/drivers/scsi/bnx2i/Makefile`
Purpose: build recipe for the `bnx2i` module.

Important symbols/configuration: `bnx2i-y := bnx2i_init.o bnx2i_hwi.o bnx2i_iscsi.o bnx2i_sysfs.o` and `obj-$(CONFIG_SCSI_BNX2_ISCSI) += bnx2i.o`.

Dependencies: `CONFIG_SCSI_BNX2_ISCSI` from Kconfig.

Integration role: shows the subset composition of the final module. In this work item, `bnx2i_init.o` and `bnx2i_hwi.o` are only part of the full driver; `bnx2i_iscsi.o`/`bnx2i_sysfs.o` are referenced but not visible here.

Risks: none in logic, but it bounds what can be inferred from this subset.

Study notes: use this to understand cross-file references that are unresolved in the prompt.

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i.h`
Purpose: central private header for the `bnx2i` driver, defining driver-wide constants, core structs, queue abstractions, endpoint state bits, stats helpers, and external APIs.

Important symbols/configuration: driver limits (`ISCSI_MAX_*`, `BNX2I_*_WQES_*`, `MAX_BD_LENGTH`, `BD_SPLIT_SIZE`), stats macros `GET_STATS_64`/`ADD_STATS_64`, major structs `generic_pdu_resc`, `io_bdt`, `bnx2i_cmd`, `bnx2i_conn`, `iscsi_cid_queue`, `bnx2i_hba`, `qp_info`, `bnx2i_endpoint`, `bnx2i_work`, `bnx2i_percpu_s`, and endpoint state flags `EP_STATE_*`.

Dependencies: kernel core APIs, SCSI/libiscsi/transport_iSCSI, CNIC interface, Broadcom mailbox definitions, and the HSI headers above.

Integration role: binds Linux SCSI/iSCSI abstractions to hardware-facing queue/context structures. Nearly every visible source file includes it and relies on its state layout and exported prototypes.

Risks: some fields are shared across IRQ/bottom-half/kthread/control paths (`work_cnt`, endpoint state, queue pointers), so locking assumptions matter. The 32-bit vs non-32-bit stats macro split also affects concurrency behavior.

Study notes: read the struct comments carefully; they are unusually informative and describe the queue model, endpoint lifecycle, and ownership boundaries better than the C code alone.

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_hwi.c`
Purpose: hardware-interface implementation for `bnx2i`: queue sizing, queue/page-table allocation, doorbell ringing, KWQE/SQ WQE construction, CQE processing, KCQE dispatch, CNIC callbacks, and endpoint doorbell mapping.

Important symbols/configuration: send paths `bnx2i_send_iscsi_*`, queue helpers `bnx2i_arm_cq_event_coalescing`, `bnx2i_get_rq_buf`, `bnx2i_put_rq_buf`, `bnx2i_ring_sq_dbell`, `bnx2i_alloc_qp_resc/free_qp_resc`, `setup_qp_page_tables`, init handshake `bnx2i_send_fw_iscsi_init_msg`, completion handlers `bnx2i_process_*`, fastpath/kcqe handlers `bnx2i_fastpath_notification`, `bnx2i_indicate_kcqe`, and exported `bnx2i_cnic_cb`.

Dependencies: `bnx2i.h`, libiscsi task/session helpers, CNIC submit/notification callbacks, DMA coherent memory, per-CPU kthreads, PCI BAR/ioremap access.

Integration role: this is the concrete firmware transport layer. It formats HSI structures into SQ/KWQ buffers, maps hardware queues and doorbells, consumes CQEs/KCQEs from firmware, and turns them into libiscsi completions or recovery actions.

Risks: binary-layout sensitivity is extreme because the code casts DMA queue memory directly to HSI structs. Queue index wrap/sequence handling (`cqe_exp_seq_sn`, RQ high bit, CQ DB `sqn`) is easy to break. Completion processing spans softirq and per-CPU kthreads; ordering assumptions matter, especially the “no out-of-order completion” comment in `bnx2i_queue_scsi_cmd_resp()`. Error handling often logs and continues, so latent state corruption may propagate.

Study notes: separate the two planes while reading: KWQE/KCQE control-plane with CNIC, and SQ/CQ/RQ fast path with per-connection QPs. Also distinguish 570x vs 57710 behavior; many branches exist only for BAR layout, page-table encoding, or doorbell semantics.

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_init.c`
Purpose: module/bootstrap logic for `bnx2i`: adapter discovery/registration with CNIC, module params, transport registration, start/stop lifecycle, per-CPU completion-thread setup, and stats export.

Important symbols/configuration: module params `event_coal_min`, `event_coal_div`, `en_tcp_dack`, `error_mask1/2`, `sq_size`, `rq_size`; adapter registry `adapter_list`; entry points `bnx2i_ulp_init/exit`, `bnx2i_start/stop`, `bnx2i_get_stats`, CPU hotplug handlers, and module init/exit.

Dependencies: `bnx2i.h`, CNIC driver registration, iSCSI transport registration, CPU hotplug, kernel threads, PCI/CNIC device identity.

Integration role: owns driver-global lifecycle. It registers the iSCSI transport and CNIC ULP, allocates `bnx2i_hba` instances per CNIC device, starts firmware init when networking is ready, and manages shutdown ordering around offloaded endpoints.

Risks: shutdown is cooperative and timeout-based; `bnx2i_stop()` waits for offload/destroy lists and active endpoints, then may force chip cleanup. Module params directly affect hardware queue sizing and protocol error masking, so misconfiguration changes runtime behavior materially. The visible subset references `bnx2i_alloc_hba/free_hba`, `bnx2i_drop_session`, and transport objects defined elsewhere.

Study notes: this file explains the top-level control flow and tunables. Read it before `bnx2i_hwi.c` if you need the lifecycle context for when queue resources and firmware handshakes happen.
