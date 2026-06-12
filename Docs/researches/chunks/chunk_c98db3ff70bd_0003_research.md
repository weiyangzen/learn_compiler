# Chunk Research: chunk_c98db3ff70bd_0003

Source: `sources/linux/drivers/scsi/lpfc/lpfc_sli.c` lines 17204-22829.

## Scope

This chunk starts inside `lpfc_rq_create()` after its local declarations and covers the tail of SLI4 receive queue creation, MRQ creation, SLI4 queue destruction, SGL/XRI/RPI/FCF/object mailbox helpers, unsolicited receive sequence assembly and abort handling, ELS transmit draining, WQE issue/preparation, multi-XRI free-pool balancing, and per-HDWQ auxiliary DMA buffer pools.

## APIs and Responsibilities

- `lpfc_rq_create()` visible tail configures and creates one header RQ and one data RQ with `LPFC_MBOX_OPCODE_FCOE_RQ_CREATE`, validates mailbox subheader status, assigns queue IDs and queue metadata, maps DUA doorbells when enabled, and links both RQs onto the parent CQ child list.
- `lpfc_mrq_create()` creates multiple NVMET header/data RQ pairs in one non-embedded version-2 RQ_CREATE mailbox, using `phba->cfg_nvmet_mrq`, contiguous queue IDs from the response base, and per-CQ associations.
- `lpfc_eq_destroy()`, `lpfc_cq_destroy()`, `lpfc_mq_destroy()`, `lpfc_wq_destroy()`, and `lpfc_rq_destroy()` issue the appropriate destroy mailbox commands when SLI is active, then remove local queue list links. `lpfc_wq_destroy()` also frees `wq->pring`; `lpfc_rq_destroy()` destroys header and data RQs as a pair.
- `lpfc_sli4_post_sgl()`, `lpfc_sli4_post_sgl_list()`, `lpfc_sli4_post_io_sgl_block()`, and `lpfc_sli4_post_io_sgl_list()` post SGL page mappings to firmware, selecting embedded single-XRI posting or non-embedded block posting based on contiguity and block size.
- XRI helpers `lpfc_sli4_next_xritag()`, `lpfc_sli4_free_xri()`, and internal `lpfc_sli4_alloc_xri()` / `__lpfc_sli4_free_xri()` maintain `xri_bmask` and `xri_used` under `hbalock`.
- Receive-frame helpers validate FC headers, map frames to vports, manage partial sequence lists, free timed-out receive buffers, handle BA_ABTS aborts, build BLS abort responses, and deliver complete sequences to ULP handlers.
- RPI helpers `lpfc_sli4_post_all_rpi_hdrs()`, `lpfc_sli4_post_rpi_hdr()`, `lpfc_sli4_alloc_rpi()`, `lpfc_sli4_free_rpi()`, `lpfc_sli4_remove_rpis()`, `lpfc_sli4_resume_rpi()`, and `lpfc_sli4_init_vpi()` maintain RPI bitmap/header resources and issue mailbox commands for RPI/VPI state.
- FCF helpers add, build, scan/read, round-robin select, clear, rediscover, and fail through FCF records. These APIs coordinate `phba->fcf` masks/lists/flags and asynchronous mailbox completion callbacks.
- Region/object helpers read configuration region 23 for link-disabled state, write firmware objects via WRITE_OBJECT, and read small firmware objects via READ_OBJECT.
- `lpfc_cleanup_pending_mbox()` removes or neuters pending REG_LOGIN/REG_VPI mailboxes for a vport, including queued, active, and completion-pending commands.
- `lpfc_drain_txq()` retries deferred ELS/MDS-loopback IOCBs from a ring txq and locally cancels IOCBs that fail to issue.
- `lpfc_wqe_bpl2sgl()` converts IOCB BPL/BDE payload descriptions into SLI4 SGEs for ELS/GEN/FCP target style WQEs.
- `lpfc_sli4_issue_wqe()` selects the correct work queue path for NVME LS, NVME/FCP/CMF, and NVMET commands, posts the WQE, attaches the command to the transmit completion queue, and polls the EQ.
- `lpfc_sli4_issue_abort_iotag()` builds an abort WQE for an in-flight SCSI/NVME IO and issues it on the same HDWQ as the original command.
- Multi-XRI pool functions rebalance IO buffers between private, public, and expedite pools and serve `lpfc_get_io_buf()` allocation requests.
- Per-HDWQ auxiliary pool APIs allocate, return, and free extra SGL chunks and FCP command/response buffers.
- `lpfc_sli_prep_wqe()` finalizes common WQE fields for ELS requests/responses, GEN requests, sequence transmit, BLS responses, and already-prepared command classes.

## Control Flow

- Queue creation follows mailbox setup, request field population, page address population, synchronous mailbox issue, subheader validation, queue metadata initialization, and child-list insertion. Error paths jump to mailbox cleanup and often leave already-created firmware queues for higher-level cleanup.
- Queue destruction skips firmware mailbox work when `LPFC_SLI_ACTIVE` is clear but still removes local list entries. Active destruction uses synchronous polling and logs mailbox status/add_status failures.
- SGL block posting groups entries by contiguous `sli4_xritag`. Non-contiguous singleton tail entries fall back to `lpfc_sli4_post_sgl()`. All posted buffers are moved to a local NVME list and then replenished through `lpfc_io_buf_replenish()`.
- Receive processing in `lpfc_sli4_handle_received_buffer()` first routes MDS/diagnostic loopback frames, validates FC R_CTL/type, extracts FCFI, maps DID/VFI/FCFI to a vport, handles unregistered VPI/PT2PT exceptions, diverts BA_ABTS to abort logic, inserts normal frames into a per-vport ordered partial sequence, and sends complete sequences to ULP.
- BA_ABTS handling copies the header before freeing the buffer, aborts partial lower-layer sequences or ULP-owned CT sequences when needed, notifies NVMET separately, or sends BA_ACC/BA_RJT through `lpfc_sli4_seq_abort_rsp()`.
- FCF round-robin selection scans `fcf_rr_bmask` from the current record, skips current/failed entries, and repopulates the mask by lower priority levels when exhausted.
- `lpfc_drain_txq()` repeatedly removes IOCBs under `ring_lock`, attempts issue through `__lpfc_sli_issue_iocb()`, accumulates hard failures on a completion list, stops on busy or empty queue, and cancels failures after releasing the ring.
- `lpfc_get_io_buf()` either uses multi-XRI private/public/expedite pools or the legacy get/put IO buffer lists, preserving an expedite reserve unless explicitly requested.

## State and Data Ownership

- Queue objects updated here include `queue_id`, `type`, `assoc_qid`, `subtype`, `host_index`, `hba_index`, `notify_interval`, `db_format`, `db_regaddr`, `list`, and `pring`.
- Mailbox objects come from `phba->mbox_mem_pool`; embedded mailbox users generally call `mempool_free()`, while non-embedded SLI4 config paths use `lpfc_sli4_mbox_cmd_free()` or `lpfc_mbox_rsrc_cleanup()`.
- `lpfc_sli4_post_sgl()` and object write paths intentionally avoid freeing timed-out interrupt-enabled mailboxes so timeout ownership remains with mailbox timeout handling.
- Receive buffers move between hardware completion ownership, `vport->rcv_buffer_list`, per-sequence `dbuf.list`, ULP IOCB wrappers, and `lpfc_in_buf_free()`. The head sequence buffer owns the ordered list of remaining frame data buffers.
- XRI/RPI allocation state is tracked by bitmaps and counters under `phba->hbalock`: `xri_bmask`, `rpi_bmask`, `xri_used`, `rpi_used`, `rpi_count`, and `next_rpi`.
- Multi-XRI allocation state is split per HDWQ into `p_multixri_pool->pvt_pool`, `pbl_pool`, `rrb_next_hwqid`, `xri_limit`, watermarks, and optional statistics; locks are per pool.
- Per-HDWQ SGL and command/response auxiliary resources live on `hdwq->sgl_list` and `hdwq->cmd_rsp_buf_list`, with temporary ownership moved to `lpfc_io_buf` lists until `lpfc_release_io_buf()` returns them.
- FCF state spans `phba->fcf.fcf_rr_bmask`, `fcf_pri_list`, `fcf_pri[]`, `current_rec`, discovery flags, event tags, and eligible counts.

## Dependencies

- Mailbox construction/issue helpers: `lpfc_sli4_config()`, `lpfc_sli_issue_mbox()`, `lpfc_sli_issue_mbox_wait()`, `lpfc_sli4_mbox_cmd_free()`, `lpfc_mbox_rsrc_cleanup()`, `lpfc_mbox_tmo_val()`, and many mailbox-specific builders/completions defined outside this chunk.
- Hardware bitfield macros and constants: `bf_set()`, `bf_get()`, queue create/destroy opcodes, CQE/RCQE/WQE field macros, R_CTL/type constants, FCF flags, status/add_status values, and SLI revision/interface constants.
- Buffer/list helpers: Linux list APIs, `list_remove_head()`, `list_get_first()`, `lpfc_in_buf_free()`, `lpfc_io_buf_replenish()`, DMA pool APIs, and `lpfc_mbuf_alloc/free()`.
- Node/vport/discovery helpers: `lpfc_findnode_did()`, `lpfc_nlp_init()`, `lpfc_enqueue_node()`, `lpfc_nlp_get/put()`, `lpfc_create_vport_work_array()`, `lpfc_destroy_vport_work_array()`, `lpfc_complete_unsol_iocb()`, and FCF discovery callbacks.
- Protocol helpers: FC header parsing macros, CT/NVMET unsolicited abort handlers, RRQ helpers, link state helpers, and ELS/FCP/NVME completion infrastructure.

## Risks and Edge Cases

- The chunk begins mid-`lpfc_rq_create()`; visible code relies on earlier initialization of `rq_create`, `mbox`, `length`, `shdr`, `status`, and `hw_page_size`.
- `lpfc_cq_destroy()` reads the subheader through `mbox->u.mqe.un.wq_create.header.cfg_shdr` after issuing a CQ_DESTROY mailbox. This may be intentional union overlay reuse, but it is a fragile cross-union access worth checking against struct layout.
- `lpfc_sli4_post_sgl()` logs mailbox failures but always returns `0`; callers treating nonzero as failure will mark failed SGL posts successful.
- `lpfc_sli4_seq_abort_rsp()` sets `xmit_bls_rsp64_oxid` twice, first to `oxid` and then to `rxid`; likely one assignment should target RXID. This is a visible correctness risk for BA_ACC/BA_RJT construction.
- Several functions index `phba->sli4_hba.hdwq[hwqid]` before validating `hwqid` bounds; `if (!qp)` checks cannot catch out-of-range array access.
- `lpfc_read_object()` copies `byte_cnt` bytes from an LPFC_BPL_SIZE buffer into `datap` without rechecking that the returned actual length is no larger than the caller's `datasz` or the allocated buffer length.
- `lpfc_sli_read_link_ste()` uses byte offsets from region data to skip TLVs; malformed lengths could move `offset` beyond `data_size` before subsequent indexed reads.
- Receive sequence cleanup/abort paths must preserve exact buffer ownership. In `lpfc_sli4_abort_partial_seq()`, data buffers in a matching sequence are freed, but the sequence head list linkage/header handling depends on the caller and surrounding receive-list conventions.
- Pool rebalancing uses multiple locks and `spin_trylock`; missed moves are tolerated, but count/list consistency depends on every allocation/release path using the matching pool lock.
- Several mailbox paths submit asynchronously and transfer ownership to completion handlers; immediate cleanup on `MBX_NOT_FINISHED` must remain consistent with each completion's expected resource release.

## Unresolved Cross-Chunk References

- The start of `lpfc_rq_create()` and all queue allocation/setup callers are outside this chunk, including the guarantees for page lists, `buffer_tag`, and cleanup after partial RQ creation failures.
- Definitions of mailbox structures, bitfield macros, queue object fields, `lpfc_sli4_config()`, and mailbox issue semantics are outside this chunk.
- Completion handlers for FCF reads, mailbox defaults, timeout processing, CT/NVMET abort handling, and ULP unsolicited IOCB handling are referenced but not defined here.
- The allocation and initialization of `p_multixri_pool`, `epd_pool`, IO buffer lists, HDWQ locks, and auxiliary DMA pools are outside this chunk.
- The exact semantics of `lpfc_sli4_poll_eq()`, WQ/CQ/EQ doorbell writes, and transmit completion queue handling are defined elsewhere.
- The next function after line 22829 is outside this chunk; any subsequent WQE preparation fields or callers that rely on the final default CQ ID setting are not visible here.
