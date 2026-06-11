# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_nvmet.c

Source group: `group-003228-29e962036d8b`
Grouped report: `Docs/researches/groups/group-003228-29e962036d8b_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nvmet.c`

Purpose: target-side NVMe/FC implementation for `lpfc`. It registers an `nvmet_fc_target_port`, receives unsolicited NVMe LS/FCP traffic from hardware RQs, assigns/recycles per-exchange contexts, issues TSEND/TRECEIVE/TRSP WQEs, and coordinates ABTS/deferred-release handling.

Important symbols/configuration:
- `lpfc_tgttemplate`: `nvmet_fc_target_template` registered with the transport; supplies LS response, FCP operation, abort, release, deferred receive, discovery event, and host callbacks.
- WQE templates: `lpfc_tsend_cmd_template`, `lpfc_treceive_cmd_template`, `lpfc_trsp_cmd_template`, initialized by `lpfc_nvmet_cmd_template()`.
- Context management:
  - `lpfc_nvmet_setup_io_context()` allocates one `lpfc_nvmet_ctxbuf`/`lpfc_async_xchg_ctx`/IOC BQ/SGLQ bundle per target XRI and spreads them across per-CPU/per-MRQ freelists.
  - `lpfc_nvmet_ctxbuf_post()` reposts or frees receive buffers and returns contexts to freelists, or immediately reuses them for queued wait-list work.
  - `lpfc_nvmet_replenish_context()` steals an entire freelist from another CPU within the same MRQ silo when a current list is empty.
- Receive path:
  - `lpfc_nvmet_unsol_fcp_event()` -> `lpfc_nvmet_unsol_fcp_buffer()` -> `lpfc_nvmet_process_rcv_fcp_req()`.
  - LS receive path: `lpfc_nvmet_handle_lsreq()`.
- Transmit path:
  - LS response: `__lpfc_nvme_xmt_ls_rsp()` plus `lpfc_nvmet_xmt_ls_rsp_cmp()`.
  - FCP response/data: `lpfc_nvmet_xmt_fcp_op()` and `lpfc_nvmet_xmt_fcp_op_cmp()`.
  - WQE builders: `lpfc_nvmet_prep_ls_wqe()`, `lpfc_nvmet_prep_fcp_wqe()`.
- Abort handling:
  - Solicited vs unsolicited split: `lpfc_nvmet_sol_fcp_issue_abort()` vs `lpfc_nvmet_unsol_fcp_issue_abort()`.
  - Common ABTS formatting helper: `lpfc_nvmet_unsol_issue_abort()`.
  - Completions: `lpfc_nvmet_sol_fcp_abort_cmp()`, `lpfc_nvmet_unsol_fcp_abort_cmp()`, `lpfc_nvmet_xmt_ls_abort_cmp()`.
  - Fast-path aborted XRI handling: `lpfc_sli4_nvmet_xri_aborted()`, `lpfc_nvmet_rcv_unsol_abort()`.

Dependencies and integration:
- Integrates with `nvmet_fc` transport via registration, `nvmet_fc_rcv_ls_req()`, `nvmet_fc_rcv_fcp_req()`, `nvmet_fc_rcv_fcp_abort()`, host invalidation, and unregister APIs.
- Depends on `lpfc` receive-queue and XRI infrastructure: RQ buffer posting/freeing, active context lists, SGLQ ownership, RRQ handling, worker queue deferral, and low-level WQE issue paths.
- Uses the shared `lpfc_async_xchg_ctx` state machine from `lpfc_nvme.h`; target correctness depends on that contract.

Risks:
- This file is highly stateful and lock-heavy. `ctxlock`, `t_active_list_lock`, `abts_nvmet_buf_list_lock`, MRQ freelist locks, and `hbalock` all interact; release/abort races are explicitly handled in many paths.
- `lpfc_nvmet_ctxbuf_post()` can immediately repurpose a just-freed context for an IO waiting on `lpfc_nvmet_io_wait_list`; that is efficient but easy to reason about incorrectly.
- `lpfc_nvmet_process_rcv_fcp_req()` has three distinct outcomes: immediate ownership transfer, deferred receive (`-EOVERFLOW`), or drop+abort. Buffer ownership changes in each case.
- WQ-full deferral (`LPFC_NVME_DEFER_WQFULL`, `wqfull_list`) adds another asynchronous lane where completions can be synthesized later by `lpfc_nvmet_wqfull_flush()`.
- ABTS handling distinguishes exchange-busy (`LPFC_NVME_XBUSY`) from ordinary abort completion; context release is intentionally delayed until both transport and firmware-side conditions are satisfied.

Study notes:
- Best reading order: templates and target template, IO-context allocation, unsolicited receive path, FCP WQE build/submit, then abort/release logic.
- The target-side lifecycle is mostly “receive buffer -> `ctxp` active list -> transport notify -> one or more FCP ops -> release or abort -> `ctxbuf_post()`”.
- The debug timing block (`lpfc_nvmet_ktime()`) documents the intended end-to-end pipeline segments and is useful for understanding the architectural stages even if debugfs is disabled.
