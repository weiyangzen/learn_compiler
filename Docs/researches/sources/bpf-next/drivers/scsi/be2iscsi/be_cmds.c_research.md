# Research: sources/bpf-next/drivers/scsi/be2iscsi/be_cmds.c

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be_cmds.c`
Purpose: firmware command/control-plane implementation for `be2iscsi`: mailbox submission, MCC ring allocation/completion, async event handling, queue creation/destruction, firmware capability queries, and error detection.

Important symbols/configuration:
- MCC lifecycle: `alloc_mcc_wrb()`, `free_mcc_wrb()`, `be_mcc_notify()`, `beiscsi_mccq_compl_wait()`, `beiscsi_process_mcc_compl()`, `__beiscsi_mcc_compl_status()`.
- Mailbox path: `be_mbox_db_ready_poll()`, `be_mbox_notify()`, `beiscsi_process_mbox_compl()`.
- Command builders: `be_wrb_hdr_prepare()`, `be_cmd_hdr_prepare()`, `be_cmd_page_addrs_prepare()`.
- Queue/resource creation: `beiscsi_cmd_eq_create()`, `beiscsi_cmd_cq_create()`, `beiscsi_cmd_mccq_create()`, `be_cmd_create_default_pdu_queue()`, `be_cmd_wrbq_create()`, `be_cmd_iscsi_post_sgl_pages()`, `beiscsi_cmd_q_destroy()`.
- HBA/FW setup: `beiscsi_check_supported_fw()`, `beiscsi_get_fw_config()`, `beiscsi_get_port_name()`, `beiscsi_set_host_data()`, `beiscsi_set_uer_feature()`, `beiscsi_init_sliport()`.
- Async/error handling: `beiscsi_process_async_event()`, `beiscsi_detect_ue()`, `beiscsi_detect_tpe()`.

Dependencies:
- Uses types/macros from `be.h`, `be_cmds.h`, `be_main.h`, `be_mgmt.h`, and iSCSI protocol headers.
- Depends heavily on MMIO/PCI config reads and DMA-coherent allocations.

Integration role:
- This file is the driver’s firmware ABI layer.
- Higher-level connection/session code issues management operations through these command helpers, while lower-level interrupt code feeds MCC completions back into the tag/waitqueue machinery here.

Risks:
- Tag lifecycle is subtle: timeout path intentionally delays freeing until late FW completion arrives.
- Some commands mutate `q_mem->dma` during page posting (`be_cmd_iscsi_post_sgl_pages()`); callers must treat that buffer descriptor carefully.
- Mix of embedded and non-embedded mailbox payloads means cleanup paths differ.
- Error handling often logs and returns generic `-EIO`/`-EBUSY`; root-cause detail is mostly in logs.
- Doorbell polling and firmware readiness checks are synchronous and can stall init paths.

Study notes:
- Read in layers: WRB/tag allocation, mailbox doorbell protocol, then individual command constructors.
- `beiscsi_get_fw_config()` is the key resource-discovery routine; it explains ULP/CID/ICD topology used elsewhere.
- Async SLI/link events mutate `phba->state` and can trigger boot-session work or session failure propagation.
