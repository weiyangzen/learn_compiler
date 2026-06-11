## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nvme.c`

Purpose: initiator-side NVMe/FC glue for the `lpfc` HBA driver. It binds `lpfc` virtual ports and nodes to the kernel `nvme_fc` transport, translates NVMe LS/FCP requests into SLI4 WQEs, handles completions/aborts, and manages the shared IO-buffer/XRI lifecycle.

Important symbols/configuration:
- `lpfc_nvme_template`: registered `nvme_fc_port_template`; exposes queue management, LS, FCP IO, abort, and LS response callbacks.
- Queue callbacks: `lpfc_nvme_create_queue()`, `lpfc_nvme_delete_queue()`. `qidx==0` is admin; other queues are mapped onto hardware queues modulo `max_hw_queues`.
- LS path: `__lpfc_nvme_ls_req()`, `lpfc_nvme_gen_req()`, `lpfc_nvme_ls_req_cmp()`, `__lpfc_nvme_ls_abort()`, `lpfc_nvme_handle_lsreq()`.
- FCP IO path: `lpfc_nvme_fcp_io_submit()`, `lpfc_nvme_prep_io_cmd()`, `lpfc_nvme_prep_io_dma()`, `lpfc_nvme_io_cmd_cmpl()`, `lpfc_nvme_fcp_abort()`.
- Buffer lifecycle: `lpfc_get_nvme_buf()` increments `ndlp->cmd_pending` when qdepth tracking is enabled; `lpfc_release_nvme_buf()` decrements it and defers release to `lpfc_abts_io_buf_list` when `LPFC_SBUF_XBUSY` is set.
- Port lifecycle: `lpfc_nvme_create_localport()`, `lpfc_nvme_destroy_localport()`, `lpfc_nvme_update_localport()`, `lpfc_nvme_register_port()`, `lpfc_nvme_unregister_port()`, `lpfc_nvme_rescan_port()`.

Dependencies and integration:
- Heavy dependence on `nvme_fc` transport types and callbacks: `nvme_fc_register_localport()`, `nvme_fc_register_remoteport()`, `nvme_fc_rcv_ls_req()`, `nvme_fc_rescan_remoteport()`, unregister/devloss helpers.
- Tight coupling to `lpfc` core: `lpfc_sli4_issue_wqe()`, `lpfc_sli_issue_abort_iotag()`, node refcounting (`lpfc_nlp_get/put`), discovery state machine, CMF accounting, VMID tagging, debugfs timing.
- Uses SLI4 WQE/BDE/SGE programming directly; ABI-relevant fields are populated with `bf_set()` and transport DMA addresses.

Risks:
- Concurrency is central: IO completion, transport abort, remote-port unregister, and PCI/offline cleanup all race on shared `lpfc_io_buf`, `ndlp`, and tx completion queues.
- `lpfc_nvme_remoteport_delete()` and unregister paths rely on flag ordering (`NVME_XPT_UNREG_WAIT`, `NVME_XPT_REGD`, shared SCSI/NVME flags); bugs here can leak refs or trigger premature node removal.
- `lpfc_nvme_adj_fcp_sgls()` embeds selected NVMe command words into the WQE when `cfg_nvme_embed_cmd` is set; that path is layout-sensitive and hardware-format-sensitive.
- `lpfc_nvme_prep_io_dma()` has complex extra-SGL/LSP boundary handling; off-by-one or `border_sge_num` misuse would corrupt DMA lists.
- Deferred-XB handling means some completions intentionally do not call transport `done()` until later abort processing; consumers must understand that delayed-completion contract.

Study notes:
- Read this as four flows: local/remote port registration, LS request/response, FCP submit/completion, and abort/drain/offline cleanup.
- The state/ref discipline is mostly encoded in flags on `ndlp`, `lpfc_io_buf`, and WQE `cmd_flag`; those are more important than the happy-path logs.
- The template’s `max_sgl_segments` and `max_hw_queues` are mutated at runtime in `lpfc_nvme_create_localport()`, so effective transport limits come from adapter config, not header constants alone.

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_nvme.h`

Purpose: shared NVMe/NVMe-target definitions for `lpfc`, including transport-facing private structures, limits, async exchange context state/flags, and cross-file function declarations.

Important symbols/configuration:
- Initiator constants: `LPFC_NVME_DEFAULT_SEGS`, `LPFC_NVME_ERSP_LEN`, `LPFC_NVME_WAIT_TMO`, `LPFC_NVME_EXPEDITE_XRICNT`, `LPFC_NVME_MAX_FB`, `LPFC_NVME_LS_TIMEOUT`.
- Target constants: `LPFC_NVMET_DEFAULT_SEGS`, RQ posting defaults, `LPFC_NVMET_WAIT_TMO`, `LPFC_NVMET_SUCCESS_LEN`, MRQ sizing.
- `lpfc_ndlp_get_nrport(ndlp)`: macro hides `ndlp->nrport` when `NVME_XPT_UNREG_WAIT` is set; important for unregister race avoidance.
- Transport private structs:
  - `lpfc_nvme_qhandle`: queue binding metadata.
  - `lpfc_nvme_lport`: vport pointer plus initiator-side stats counters.
  - `lpfc_nvme_rport`: backpointers to lport, transport rport, and `ndlp`.
  - `lpfc_nvme_fcpreq_priv`: per-request storage of `lpfc_io_buf`.
  - `lpfc_nvmet_tgtport`: target-port private state plus extensive stats.
  - `lpfc_nvmet_ctx_info`: per-CPU/per-MRQ freelist metadata for target IO contexts.
  - `lpfc_async_xchg_ctx`: core target-side exchange context; carries request state, flags, DMA buffer ownership, hardware queue, and debug timestamps.
- `LPFC_NVME_STE_*` and `LPFC_NVME_*` flag values define the target-side state machine contract used throughout `lpfc_nvmet.c`.

Dependencies and integration:
- Includes public NVMe headers: `<linux/nvme.h>`, `<linux/nvme-fc-driver.h>`, `<linux/nvme-fc.h>`.
- Exposes cross-file APIs used by both initiator and target implementations, especially LS request/response helpers and target abort/response helpers.

Risks:
- `lpfc_async_xchg_ctx` is the key shared concurrency object; misuse of `state`, `flag`, or `rqb_buffer` ownership will break abort/release ordering.
- The `lpfc_ndlp_get_nrport` macro bakes policy into a macro rather than a function; callers need to understand it masks a real pointer during unregister wait.
- Segment-limit constants are transport-visible and tied to comment assumptions about page alignment and SGL layout.

Study notes:
- This header is effectively the NVMe control-plane/data-plane contract between `lpfc_nvme.c` and `lpfc_nvmet.c`.
- The target code is easiest to follow if you memorize the `LPFC_NVME_STE_*` progression and the meanings of `LPFC_NVME_ABORT_OP`, `LPFC_NVME_XBUSY`, `LPFC_NVME_CTX_RLS`, and `LPFC_NVME_TNOTIFY`.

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
