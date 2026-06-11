# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_nvme.c

Source group: `group-003228-29e962036d8b`
Grouped report: `Docs/researches/groups/group-003228-29e962036d8b_research.md`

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
