# Chunk Research: chunk_2edf671a56da_0001

Source path: `sources/linux/drivers/scsi/lpfc/lpfc_els.c`
Line range: 1-8377

## Scope and Role

This chunk covers the first major portion of the LPFC Extended Link Service implementation. It starts with includes, forward declarations, and generic ELS IOCB allocation helpers, then implements fabric login/discovery issuance and completion paths, ELS retry and delayed-retry policy, ELS response builders, diagnostic ELS support, RDP/LCB handling, and the beginning of RSCN processing. The chunk ends inside `lpfc_els_handle_rscn()`, so the complete RSCN name-server query path continues outside this report.

The file is kernel driver code for Broadcom/Emulex Fibre Channel HBAs. It depends on LPFC core structures (`struct lpfc_hba`, `struct lpfc_vport`, `struct lpfc_nodelist`, `struct lpfc_iocbq`), SLI3/SLI4 transport helpers, mailbox helpers, FC-LS payload definitions, SCSI transport event reporting, and several discovery state-machine routines defined elsewhere.

## APIs and Entry Points in This Chunk

- `lpfc_els_chk_latt()` detects pending link attention during discovery on pre-SLI4 adapters, marks `FC_ABORT_DISCOVERY`, and may issue `CLEAR_LA`.
- `lpfc_prep_els_iocb()` allocates and initializes a generic ELS IOCB/WQE, DMA command buffer, optional response buffer, and BPL entries for later command-specific filling.
- Fabric/VFI setup APIs include `lpfc_issue_fabric_reglogin()`, `lpfc_issue_reg_vfi()`, and `lpfc_issue_unreg_vfi()`.
- FLOGI issuance and completion are handled by `lpfc_issue_els_flogi()`, `lpfc_cmpl_els_flogi()`, `lpfc_cmpl_els_flogi_fabric()`, `lpfc_cmpl_els_flogi_nport()`, `lpfc_initial_flogi()`, and `lpfc_els_abort_flogi()`.
- FDISC appears as a forward-referenced command here through `lpfc_initial_fdisc()`, retry logic, and declarations; its implementation is outside this chunk.
- PLOGI/PRLI/ADISC/LOGO flows are implemented through `lpfc_issue_els_plogi()`, `lpfc_cmpl_els_plogi()`, `lpfc_issue_els_prli()`, `lpfc_cmpl_els_prli()`, `lpfc_issue_els_adisc()`, `lpfc_cmpl_els_adisc()`, `lpfc_issue_els_logo()`, and `lpfc_cmpl_els_logo()`.
- Discovery fan-out helpers `lpfc_more_plogi()`, `lpfc_more_adisc()`, `lpfc_els_disc_plogi()`, `lpfc_els_disc_adisc()`, `lpfc_adisc_done()`, and `lpfc_rscn_disc()` control bounded discovery concurrency.
- `lpfc_els_retry()`, `lpfc_els_retry_delay()`, `lpfc_els_retry_delay_handler()`, and `lpfc_cancel_retry_delay_tmo()` implement command retry policy, delayed timers, and worker event handoff.
- Memory/resource cleanup is centralized in `lpfc_els_free_data()`, `lpfc_els_free_bpl()`, and `lpfc_els_free_iocb()`.
- Response helpers include `lpfc_els_rsp_acc()`, `lpfc_els_rsp_reject()`, `lpfc_els_rsp_adisc_acc()`, `lpfc_els_rsp_prli_acc()`, `lpfc_els_rsp_rnid_acc()`, `lpfc_els_rsp_echo_acc()`, `lpfc_issue_els_edc_rsp()`, and completion callbacks `lpfc_cmpl_els_rsp()` and `lpfc_cmpl_els_logo_acc()`.
- Fabric diagnostic functions include `lpfc_issue_els_scr()`, `lpfc_issue_els_rscn()`, `lpfc_issue_els_farpr()`, `lpfc_issue_els_rdf()`, `lpfc_els_rcv_rdf()`, `lpfc_issue_els_edc()`, and `lpfc_cmpl_els_edc()`.
- RDP and LCB processing includes descriptor-format helpers, synchronous/asynchronous SFP/mailbox fetch helpers, `lpfc_els_rcv_rdp()`, `lpfc_els_rdp_cmpl()`, `lpfc_els_rcv_lcb()`, `lpfc_sli4_set_beacon()`, and `lpfc_els_lcb_rsp()`.
- RSCN processing begins with `lpfc_els_flush_rscn()`, `lpfc_rscn_payload_check()`, `lpfc_rscn_recovery_check()`, `lpfc_send_rscn_event()`, `lpfc_els_rcv_rscn()`, and the beginning of `lpfc_els_handle_rscn()`.

## Control Flow

The common send path starts with `lpfc_prep_els_iocb()`. Callers fill the payload, assign a completion callback, take an `ndlp` reference with `lpfc_nlp_get()`, then submit through either `lpfc_sli_issue_iocb()` or the fabric-gated `lpfc_issue_fabric_iocb()`. Completion callbacks read transport status through `get_job_ulpstatus()` and `get_job_word4()`, optionally retry through `lpfc_els_retry()`, call the discovery state machine, release IOCB buffers, and drop the held node reference.

FLOGI is the initial topology discriminator. `lpfc_issue_els_flogi()` sends service parameters to the fabric DID and sets `HBA_FLOGI_ISSUED`/`HBA_FLOGI_OUTSTANDING`. `lpfc_cmpl_els_flogi()` handles FIP FCF failover on failure, retries when policy allows, and on success parses the LS_ACC service parameters. Fabric responses go through `lpfc_cmpl_els_flogi_fabric()`, which updates RATOV/EDTOV, fabric names, NPIV support, VFI/RPI registration requirements, and may start SCR/name-server discovery. Point-to-point responses go through `lpfc_cmpl_els_flogi_nport()`, which assigns local/remote NPort IDs based on WWPN ordering and starts PLOGI or waits for the peer.

PLOGI, PRLI, and ADISC are driven by node state. PLOGI completion confirms the remote WWPN with `lpfc_plogi_confirm_nport()`, which may swap or replace `ndlp` objects while preserving flags, states, NVMe rport pointers, FC4 type, and active RRQ bitmaps. PRLI supports both FCP and NVMe FC4 types; `lpfc_issue_els_prli()` can send two PRLIs from a single call and tracks outstanding PRLIs with `vport->fc_prli_sent` and `ndlp->fc4_prli_sent`. ADISC validates existing logins before PLOGI-based rediscovery.

Discovery fan-out uses `vport->num_disc_nodes` and `vport->cfg_discovery_threads`. `lpfc_els_disc_adisc()` and `lpfc_els_disc_plogi()` walk `vport->fc_nodes`, issue work for NPR nodes, and set `FC_NLP_MORE` when more work remains. Completion paths call `lpfc_more_adisc()` or `lpfc_more_plogi()` to continue issuing work until counters reach zero, at which point discovery timers are cancelled and RSCN processing may resume.

The retry path is status-specific. `lpfc_els_retry()` handles local rejects, remote/fabric busy/reject statuses, LS_RJT reason and explanation codes, FLOGI infinite retry outside loopback, FDISC retry up to devloss timeout, FDMI retry, special NVMe PRLI point-to-point rejection handling, and optional link reset after name-server PLOGI sequence timeout. Delayed retry stores `ndlp->nlp_last_elscmd`, `ndlp->nlp_retry`, sets `NLP_DELAY_TMO`, arms `nlp_delayfunc`, and later reissues from `lpfc_els_retry_delay_handler()`.

Response control flow mirrors unsolicited ELS handling. `lpfc_els_rsp_acc()` builds ACC payloads for generic ACC, FLOGI/PLOGI service parameters, PRLO, and RDF; `lpfc_els_rsp_reject()` builds LS_RJT. `lpfc_cmpl_els_rsp()` optionally issues a deferred mailbox register-login after an ACC, handles point-to-point registration shortcut behavior, clears response-related flags, and applies special NPIV/drop-node and deferred-FLOGI-ACC reference cleanup rules.

Diagnostic control flow negotiates fabric capabilities. SCR and RDF use `lpfc_cmpl_els_disc_cmd()` with one timeout retry. EDC uses the same completion wrapper but delegates to `lpfc_cmpl_els_edc()`, which parses TLV descriptors, chooses least-common congestion signal settings, logs link fault descriptors, and falls back to FPIN-only RDF behavior if no usable congestion descriptor is received. RDP collects SFP page A0/A2 and link statistics through mailbox operations and sends a multi-descriptor ACC or LS_RJT. LCB validates beacon requests, sends a SET_BEACON_CONFIG mailbox, then returns ACC or LS_RJT from the mailbox completion.

RSCN receive flow begins in `lpfc_els_rcv_rscn()`. It posts vendor and FC transport events, ignores point-to-point and early-discovery cases after ACC, filters NPIV self-vport-only RSCNs, serializes access to `fc_rscn_id_list` with `fc_rscn_flush`, merges or queues deferred payloads where possible, sets `FC_RSCN_MODE`/`FC_RSCN_DEFERRED`/`FC_RSCN_DISCOVERY`, sends ACC, triggers node recovery for affected nodes, and calls `lpfc_els_handle_rscn()`.

## State and Data Mutations

- `vport->fc_flag` is central: this chunk sets and clears `FC_ABORT_DISCOVERY`, `FC_FABRIC`, `FC_PUBLIC_LOOP`, `FC_PT2PT`, `FC_PT2PT_PLOGI`, `FC_PT2PT_NO_NVME`, `FC_DISC_DELAYED`, `FC_VPORT_NEEDS_REG_VPI`, `FC_VPORT_NEEDS_INIT_VPI`, `FC_VFI_REGISTERED`, `FC_NLP_MORE`, `FC_NDISC_ACTIVE`, `FC_RSCN_MODE`, `FC_RSCN_DISCOVERY`, `FC_RSCN_DEFERRED`, and timer-related flags.
- `vport` topology/service state is updated through `fc_myDID`, `fc_prevDID`, fabric names, `fc_sparam`, `fc_rscn_id_list`, `fc_rscn_id_cnt`, `fc_rscn_flush`, `fc_ns_retry`, `num_disc_nodes`, `fc_prli_sent`, VMID flags, and FDMI masks.
- `phba` state includes link timing (`fc_ratov`, `fc_edtov`), fabric parameters (`fc_fabparam`), FCF discovery flags, FIP CVL event tags, `hba_flag`, `link_flag`, congestion settings (`cgn_reg_signal`, `cgn_reg_fpin`, `cgn_sig_freq`), SFP alarm/warning state, and ELS statistics counters.
- `ndlp` state is heavily mutated: `nlp_state`, `nlp_prev_state`, `nlp_flag`, `nlp_type`, `nlp_fc4_type`, `nlp_fcp_info`, `fc4_xpt_flags`, `nlp_rpi`, `nlp_DID`, `nlp_retry`, `nlp_last_elscmd`, `nlp_defer_did`, `vmid_support`, NVMe first burst fields, active RRQ bitmaps, `rport`, and `nrport`.
- Reference lifetime is explicit. Most submitted IOCBs take an `ndlp` reference before issue and completions call `lpfc_els_free_iocb()` plus `lpfc_nlp_put()`. Some paths add extra references for deferred work, mailbox callbacks, RDP/LCB contexts, or point-to-point deferred FLOGI ACC; these have matching cleanup in timer, mailbox, or completion paths.
- DMA ownership is transferred in a few places. RSCN deferral stores `cmdiocb->cmd_dmabuf` in `vport->fc_rscn_id_list` and nulls `cmdiocb->cmd_dmabuf` so the generic unsolicited cleanup will not free it.

## Dependencies

This chunk depends on FC-LS and SCSI transport structures from Linux headers (`fc_els_*`, RDP/LCB/RDF/EDC descriptors, `fc_host_post_event()`, `fc_host_post_vendor_event()`) and LPFC-local hardware/state APIs from included headers. Important external helpers include `lpfc_sli_get_iocbq()`, `lpfc_sli_prep_els_req_rsp()`, `lpfc_sli_issue_iocb()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, mailbox builders such as `lpfc_reg_rpi()`, `lpfc_reg_vfi()`, `lpfc_config_link()`, `lpfc_unreg_vfi()`, and discovery helpers such as `lpfc_disc_state_machine()`, `lpfc_disc_start()`, `lpfc_do_scr_ns_plogi()`, `lpfc_start_fdiscs()`, `lpfc_issue_gidft()`, and `lpfc_issue_gidpt()`.

Concurrency and lifetime depend on kernel primitives and LPFC locks: `phba->hbalock`, `ndlp->lock`, `shost->host_lock`, timers, work events, mempools, krefs, DMA mailbox buffers, and list traversal macros. SLI4 paths rely on WQE bitfield helpers (`bf_get`/`bf_set`) while SLI3 paths manipulate IOCB fields directly.

## Risks and Edge Cases

- Node reference balancing is intricate. Many error and retry paths manually pair `lpfc_nlp_get()`, `lpfc_nlp_put()`, `NLP_DROPPED`, mailbox-held refs, and delayed retry refs; mistakes can leak nodes or free them while completions still refer to them.
- `lpfc_plogi_confirm_nport()` swaps `ndlp` identities and selected state between nodes while preserving transport and RRQ state. This is sensitive to locking, stale pointers, and assumptions about duplicate DID/WWPN combinations.
- Retry policy can create long-lived or effectively infinite retries for FLOGI, name-server PLOGI, FDMI, or FDISC. This is intentional for discovery robustness but can hide persistent fabric/configuration faults and keep timers/work active.
- RSCN payload handling stores received DMA buffers and merges payloads in-place up to `LPFC_BPL_SIZE`. The `fc_rscn_flush` token is not a normal lock across the whole walk, so callers rely on disciplined flag setting to avoid concurrent list mutation.
- EDC and RDP descriptor parsing/building is length-sensitive. The EDC path checks TLV truncation, but RDP response construction assumes `struct fc_rdp_res_frame` has enough space for all appended descriptors and updates the BPL after calculating the real length.
- Endianness is mixed across FC structures. Many fields use `cpu_to_be*()`/`be*_to_cpu()`, but comments note some structures are defined as mixed BE/LE and intentionally avoid byte swapping.
- SLI3 and SLI4 branches often share logic but use different field layouts, mailbox behavior, and support constraints. Changes must preserve both paths unless the caller has already gated by SLI revision.
- Some paths intentionally ignore or downgrade errors, such as LOGO completion failures, missing EDC descriptors falling back to RDF FPIN-only registration, and point-to-point RSCN acceptance without normal fabric rediscovery.

## Unresolved Cross-Chunk References

- `lpfc_issue_els_fdisc()`, `lpfc_cmpl_els_fdisc()`, NPIV LOGO handling, fabric IOCB queueing/abort helpers, timeout handlers, unsolicited ELS dispatch, and VMID ELS functions are declared or called here but implemented after line 8377.
- `lpfc_els_handle_rscn()` is cut off at the chunk boundary after beginning the name-server query branch. Its full behavior for GID_FT/GID_PT failures, name-server PLOGI creation, and RSCN cleanup/continuation must be read in the next chunk.
- Many discovery state-machine events invoked here (`NLP_EVT_CMPL_PLOGI`, `NLP_EVT_CMPL_PRLI`, `NLP_EVT_CMPL_ADISC`, `NLP_EVT_CMPL_LOGO`, `NLP_EVT_DEVICE_RM`, `NLP_EVT_DEVICE_RECOVERY`) depend on state-machine definitions outside this file/chunk.
- Mailbox completions referenced from this chunk, including fabric register login, VFI/VPI registration, local config link, FC register login, RDP page completions, and congestion signal configuration, are external to this line range or in other files.
- The unsolicited receive dispatcher that decides when to call `lpfc_els_rcv_rscn()`, `lpfc_els_rcv_rdp()`, `lpfc_els_rcv_lcb()`, RDF/EDC receive handling, and response helpers appears later in `lpfc_els.c` outside this chunk.
