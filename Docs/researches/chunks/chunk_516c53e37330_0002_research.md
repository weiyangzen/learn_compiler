# Chunk Research: chunk_516c53e37330_0002

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_els.c`
Line range: 8378-12579

## Scope

This chunk is the latter half of the LPFC ELS implementation. It starts inside the tail of `lpfc_els_handle_rscn()` and then covers unsolicited ELS receive handlers, ELS timeout and flush logic, vendor and FPIN event reporting, unsolicited-buffer dispatch, NPIV/FDISC registration flows, fabric IOCB throttling, SLI4 ELS XRI abort cleanup, ABTS recovery, and VMID QFPA/UVEM ELS support.

The visible code is callback-heavy and state-machine-oriented. Most functions either build and issue an ELS IOCB/mailbox command, process an unsolicited ELS payload, or complete an asynchronous command by updating `lpfc_vport`, `lpfc_hba`, `lpfc_nodelist`, and queue state. The chunk depends heavily on ELS preparation/response helpers and discovery state-machine functions defined earlier in the same file or elsewhere in the driver.

## APIs And Entry Points

- RSCN tail: visible lines finish `lpfc_els_handle_rscn()`, deciding whether to issue GID_FT/GID_PT name-server queries, re-login to the NameServer, or flush queued RSCNs.
- Unsolicited ELS handlers: `lpfc_els_rcv_flogi()`, `lpfc_els_rcv_rnid()`, `lpfc_els_rcv_echo()`, `lpfc_els_rcv_lirr()`, `lpfc_els_rcv_rrq()`, `lpfc_els_rcv_rls()`, `lpfc_els_rcv_rtv()`, `lpfc_els_rcv_rpl()`, `lpfc_els_rcv_farp()`, `lpfc_els_rcv_farpr()`, `lpfc_els_rcv_fan()`, and `lpfc_els_rcv_edc()`.
- Response builders and completions: `lpfc_els_rsp_rls_acc()` builds RLS ACC after `MBX_READ_LNK_STAT`; `lpfc_els_rsp_rpl_acc()` builds RPL ACC; `lpfc_cmpl_els_qfpa()` and `lpfc_cmpl_els_uvem()` complete VMID-related ELS requests.
- RRQ issue path: `lpfc_issue_els_rrq()` sends an RRQ for an active exchange recovery qualifier; `lpfc_send_rrq()` resolves the node and checks whether the RRQ is still active.
- Timeout and flush APIs: `lpfc_els_timeout()`, `lpfc_els_timeout_handler()`, `lpfc_els_flush_cmd()`, and `lpfc_els_flush_all_cmd()`.
- Event reporting: `lpfc_send_els_failure_event()`, `lpfc_send_els_event()`, `lpfc_display_fpin_wwpn()`, and the FPIN descriptor handlers `lpfc_els_rcv_fpin_li()`, `lpfc_els_rcv_fpin_del()`, `lpfc_els_rcv_fpin_peer_cgn()`, `lpfc_els_rcv_fpin_cgn()`, plus exported `lpfc_els_rcv_fpin()`.
- Unsolicited receive dispatch: `lpfc_els_unsol_buffer()` routes decoded ELS commands to local handlers or discovery events; `lpfc_els_unsol_event()` maps unsolicited IOCB buffers and hands them to the dispatcher.
- Fabric and NPIV discovery: `lpfc_start_fdmi()`, `lpfc_do_scr_ns_plogi()`, `lpfc_cmpl_reg_new_vport()`, `lpfc_register_new_vport()`, `lpfc_cancel_all_vport_retry_delay_timer()`, `lpfc_retry_pport_discovery()`, `lpfc_fabric_login_reqd()`, `lpfc_cmpl_els_fdisc()`, `lpfc_issue_els_fdisc()`, `lpfc_cmpl_els_npiv_logo()`, and `lpfc_issue_els_npiv_logo()`.
- Fabric IOCB scheduler: `lpfc_fabric_block_timeout()`, `lpfc_unblock_fabric_iocbs()`, `lpfc_cmpl_fabric_iocb()`, `lpfc_issue_fabric_iocb()`, and abort helpers for vport, nport, and HBA fabric queues.
- SLI4 abort and recovery helpers: `lpfc_sli4_vport_delete_els_xri_aborted()`, `lpfc_sli4_els_xri_aborted()`, and `lpfc_sli_abts_recover_port()`.
- VMID helpers: `lpfc_vmid_get_cs_ctl()` is exported; local bitmap helpers manage CS_CTL allocation. `lpfc_issue_els_qfpa()` queries fabric priority ranges; `lpfc_vmid_uvem()` instantiates or deinstantiates VMID mappings with UVEM.

## Control Flow

Unsolicited ELS flow enters through `lpfc_els_unsol_event()`. It decodes IOCB completion status, BDE count, vport identity for SLI3 NPIV, and receive buffers. It then attaches one or two DMA buffers to the IOCB, calls `lpfc_els_unsol_buffer()`, and frees any buffers the handler did not consume.

`lpfc_els_unsol_buffer()` is the main dispatcher. It rejects or drops frames when there is no vport/buffer, the IOCB status is nonzero, link attention is pending, the vport is unloading, discovery is delayed for non-PLOGI commands, or the node is in device-loss. It creates a temporary `ndlp` for unknown DIDs, takes an IOCB node reference, normalizes RSCN opcodes, logs receipt, gates most commands until fabric configuration has progressed, and then switches on the ELS command. Login-related commands are passed to `lpfc_disc_state_machine()`; simple services build ACC or LS_RJT responses; FPIN is parsed without reply; RDF is accepted only from `Fabric_Cntl_DID`. The common `lsrjt` exit sends reject responses and drops new temporary nodes; a special repeated point-to-point FLOGI case can bounce the link with `lpfc_init_link()`.

Point-to-point FLOGI receive handling is special. `lpfc_els_rcv_flogi()` rejects loop-topology FLOGI, checks service parameters, compares local and remote WWPNs, assigns point-to-point DIDs, toggles `FC_PT2PT`, clears fabric/public-loop flags, stores fabric parameters, and either sends ACC immediately or defers ACC until the local FLOGI has been issued. A self-WWPN FLOGI is treated as loopback: pre-SLI4 reinitializes link, while SLI4 sets `LS_EXTERNAL_LOOPBACK` and aborts outstanding FLOGI.

Several handlers have asynchronous response flow. `lpfc_els_rcv_rls()` issues a `MBX_READ_LNK_STAT` mailbox; `lpfc_els_rsp_rls_acc()` later builds the RLS ACC from mailbox counters and sends it on the ELS ring. FDISC and vport registration are also asynchronous: `lpfc_issue_els_fdisc()` sends fabric-scheduled FDISC; `lpfc_cmpl_els_fdisc()` handles retries, fabric-login-required recovery, DID changes, VPI unregister/register, and name-server SCR login; `lpfc_register_new_vport()` issues a mailbox whose completion is `lpfc_cmpl_reg_new_vport()`.

ELS timeout flow starts with the timer callback setting `WORKER_ELS_TMO`; `lpfc_els_timeout_handler()` scans ELS `txcmplq`, skips libdfc and abort/close/FARP/FARPR/FDISC commands, decrements driver timeout counters, builds an abort list, issues aborts, kicks heartbeat timeout, and rearms the timer if commands remain. Flush flow is broader: `lpfc_els_flush_cmd()` aborts queued fabric IOCBs, aborts or cancels outstanding ELS tx completions, changes completion callbacks to link-down cleanup when needed, cancels pending txq IOCBs, and also drains pport fabric IOCBs. `lpfc_els_flush_all_cmd()` applies this per vport.

Fabric IOCBs are serialized by `fabric_iocb_count`, `fabric_iocb_list`, and `FABRIC_COMANDS_BLOCKED`. `lpfc_issue_fabric_iocb()` either wraps the command completion with `lpfc_cmpl_fabric_iocb()` and issues it immediately, or queues it. Completion can temporarily block fabric commands on fabric/NPort busy, temporary reject, or logical busy; it restores the original completion, decrements the outstanding count, and resumes queued work unless blocked. A 100 ms timer posts `WORKER_FABRIC_BLOCK_TMO`, and `lpfc_unblock_fabric_iocbs()` clears the block and resumes one queued IOCB at a time.

FPIN flow parses a multi-descriptor FPIN into per-descriptor actions. Link integrity, delivery, and peer congestion descriptors are logged and delivered upward. Congestion descriptors can be consumed by the driver's congestion-management logic: credit-stall and oversubscription alarm/warning descriptors increment congestion counters, update the congestion info page CRC, capture event frequency, and may suppress upper-layer delivery when the driver already acted.

VMID flow uses QFPA to populate fabric priority/CS_CTL ranges and UVEM to instantiate/deinstantiate VMIDs. QFPA completion copies the response, allocates `vmid_priority.vmid_range`, converts low/high ranges based on even/odd local VE IDs, repopulates `vmid_priority_range`, and marks QFPA complete. UVEM builds VEM and instantiated/deinstantiated VE descriptors; completion marks VMID in-use globally and marks a VMID registered only on successful instantiation.

## State And Data Effects

- `vport->fc_flag` is central. This chunk sets and clears `FC_PT2PT`, `FC_PT2PT_PLOGI`, `FC_FABRIC`, `FC_PUBLIC_LOOP`, `FC_DISC_DELAYED`, `FC_VPORT_NEEDS_REG_VPI`, `FC_VPORT_NEEDS_INIT_VPI`, `FC_VPORT_CVL_RCVD`, `FC_VPORT_LOGO_RCVD`, `FC_NDISC_ACTIVE`, and related discovery/load flags.
- `vport->port_state`, `fc_myDID`, `fc_prevDID`, `rcv_flogi_cnt`, fabric names, VMID flags, VMID priority ranges, VMID host UUID, and vport transport state are mutated by FLOGI, FDISC, FAN, registration, and VMID paths.
- `phba` state updated here includes `link_flag`, `hba_flag` checks, `defer_flogi_acc`, `fc_fabparam`, `fc_stat` receive/transmit counters, congestion-management fields and atomics, `fabric_iocb_count`, `fabric_iocb_list`, `bit_flags`, SLI4 SGL lists, and pport VMID state.
- `ndlp` state is used for discovery and lifetime management. The chunk changes node state with `lpfc_nlp_set_state()`, sets `NLP_FABRIC`, `NLP_LOGO_SND`, `NLP_ISSUE_LOGO`, and clears FCP-2 device bits during ABTS recovery. Many IOCB and mailbox paths take explicit `lpfc_nlp_get()` references and release them in completions or error paths.
- Hardware-facing payloads are built in DMA buffers for ACC, RRQ, FDISC, LOGO, QFPA, and UVEM. SLI3 IOCB fields and SLI4 WQE fields are both handled, especially context tags, receive OXIDs, source IDs, and response exchange IDs.
- Queue/list state includes ELS ring `txq` and `txcmplq`, IOCB `dlist` temporary abort lists, `fabric_iocb_list`, and SLI4 `lpfc_abts_els_sgl_list`/`lpfc_els_sgl_list`.
- Timers and worker event bits are used for ELS timeout, delayed discovery, retry delay, fabric blocking, and FLOGI retry.

## Dependencies

This chunk depends on earlier local ELS helpers such as `lpfc_prep_els_iocb()`, `lpfc_els_rsp_acc()`, `lpfc_els_rsp_reject()`, `lpfc_els_rsp_echo_acc()`, `lpfc_els_rsp_rnid_acc()`, `lpfc_els_clear_rrq()`, `lpfc_cmpl_els_rsp()`, `lpfc_cmpl_els_rrq()`, `lpfc_els_retry()`, `lpfc_els_free_iocb()`, `lpfc_els_chk_latt()`, `lpfc_check_sparm()`, `lpfc_plogi_confirm_nport()`, and EDC/RDF/LCB/RDP helpers from earlier chunks.

Discovery and node behavior depends on `lpfc_disc_state_machine()`, `lpfc_nlp_init()`, `lpfc_findnode_did()`, `lpfc_nlp_get()/put()`, `lpfc_check_nlp_post_devloss()`, `lpfc_unreg_rpi()`, `lpfc_cleanup_pending_mbox()`, transport vport state helpers, FDMI/NameServer login functions, and RSCN/name-server query functions.

SLI and mailbox dependencies include `lpfc_sli_issue_iocb()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_abort_iotag()`, `lpfc_sli_cancel_iocbs()`, `lpfc_phba_elsring()`, `lpfc_read_lnk_stat()`, `lpfc_reg_vpi()`, `lpfc_init_vpi()`, `lpfc_issue_init_vpi()`, `lpfc_issue_init_vfi()`, `lpfc_issue_reg_vfi()`, `lpfc_mbx_unreg_vpi()`, SLI4 RPI unregister helpers, WQE/IOCB accessors, and mailbox memory pools.

Kernel and FC stack dependencies include timers, spinlocks, atomics, lists, bitmap helpers, endian conversion, `fc_host_post_vendor_event()`, `fc_host_fpin_rcv()`, and SCSI host locks. Congestion management depends on CMF fields, FPIN descriptor definitions, TLV walking helpers, string lookup tables, and `lpfc_cgn_*` helpers.

## Risks And Invariants

- The chunk relies on balanced `ndlp` references across asynchronous IOCB/mailbox completions. Error paths frequently free IOCBs and then explicitly `lpfc_nlp_put(ndlp)`; double-put or missing put bugs would be easy when changing these paths.
- `lpfc_els_rsp_rls_acc()` clears `pmb->ctx_ndlp` and drops the mailbox-held reference before allocating/sending the response. If mailbox status is nonzero, it frees the mailbox without an obvious local `lpfc_nlp_put(ndlp)`, so the lifetime contract with mailbox failure handling must be verified in the mailbox layer or surrounding chunks.
- `lpfc_els_unsol_buffer()` can replace `ndlp` via `lpfc_plogi_confirm_nport()` after `elsiocb->ndlp` was already set. The final put is on `elsiocb->ndlp`, not necessarily the local `ndlp`; consumers must preserve that distinction.
- Deferred FLOGI ACC stores `phba->defer_flogi_acc.ndlp` with an extra reference and leaves temporary node cleanup to later deferred-ACC reset paths outside this chunk.
- The fabric IOCB scheduler intentionally notes an ordering weakness: immediate issue only checks outstanding count and blocked state, not whether `fabric_iocb_list` already has queued commands. New fabric commands can jump ahead of queued IOCBs.
- `fabric_iocb_count` has `BUG_ON()` checks for impossible counts. Incorrect callback wrapping/restoration or cancellation can panic the kernel rather than fail softly.
- ELS timeout scans and aborts under `hbalock` and sometimes `ring_lock`; the code deliberately moves work to local lists before issuing aborts. Lock ordering must be preserved.
- `lpfc_els_flush_all_cmd()` iterates vports while holding `port_list_lock` and calls the heavy `lpfc_els_flush_cmd()` for each vport. Any future changes inside flush must not introduce lock inversions with port-list management.
- Several payload builders appear to use `be32_to_cpu()` where `cpu_to_be32()` would be the more typical store direction, for example RPL/LOGO/UVEM descriptor fields. This may be intentional because constants are already big-endian encoded, but it is a cross-chunk/endian contract worth checking before reuse.
- FPIN parsing mutates the received FPIN buffer to deliver one descriptor at a time. This assumes the buffer is writable, not reused in original multi-descriptor form, and large enough for the `memcpy()` reshaping.
- VMID QFPA completion copies `len + 8` bytes into `vport->qfpa_res` using a length from the fabric response. The allocation is based on `FCELSSIZE / sizeof(*vport->qfpa_res)`, so the effective bounds depend on the response buffer contract and `LPFC_QFPA_SIZE`/`FCELSSIZE` definitions outside this chunk.
- `lpfc_sli4_vport_delete_els_xri_aborted()` sets `ndlp = sglq_entry->ndlp`, nulls the entry, then checks `ndlp->nlp_DID` in the unloading/Fabric_DID special case. The check is inside an outer `sglq_entry->ndlp` condition, so `ndlp` should be non-NULL, but any future restructuring must keep that invariant.
- `lpfc_sli_abts_recover_port()` only recovers mapped nodes, clears `NLP_FCP_2_DEVICE`, sets `NLP_ISSUE_LOGO`, and unregisters RPI. The actual LOGO/relogin recovery sequence is outside this chunk.

## Unresolved Cross-Chunk References

- The chunk starts mid-function in `lpfc_els_handle_rscn()`. The earlier RSCN accumulation, filtering, and state setup are needed to fully explain when the visible GID_FT/GID_PT and NameServer relogin branches run.
- Core ELS allocation, free, retry, ACC/RJT response formatting, FLOGI issue/defer completion, PLOGI/PRLI/ADISC/LOGO completions, and many discovery state transitions are defined before this range.
- EDC response building and `lpfc_least_capable_settings()` are partially outside this chunk; this chunk shows EDC receive parsing and configuration callout, not the full negotiation implementation.
- The worker thread paths that consume `WORKER_ELS_TMO` and `WORKER_FABRIC_BLOCK_TMO` are outside this range.
- The mailbox framework's ownership rules for `ctx_ndlp` on failed mailbox completion are not visible here.
- The full VMID lifecycle, including who calls `lpfc_issue_els_qfpa()`, `lpfc_vmid_uvem()`, `lpfc_vmid_get_cs_ctl()`, and `lpfc_reinit_vmid()`, is outside this chunk.
- The next chunk/file boundary is at the end of `lpfc_cmpl_els_uvem()`; follow-on VMID or ELS helpers, if any, are not visible in this requested range.
