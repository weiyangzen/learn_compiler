# Research: sources/bpf-next/drivers/infiniband/ulp/iser/iser_initiator.c

Source group: `group-002012-97872f553aae`
Grouped report: `Docs/researches/groups/group-002012-97872f553aae_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/iser_initiator.c`
- Purpose: command/data path for the initiator side. It prepares SCSI READ/WRITE commands for RDMA, allocates login/RX buffers, posts receives, sends control PDUs, sends data-out PDUs, and handles CQ completions for login, responses, and send completions.
- Important symbols/configuration: `iser_prepare_read_cmd()`, `iser_prepare_write_cmd()`, `iser_send_command()`, `iser_send_data_out()`, `iser_send_control()`, `iser_alloc_rx_descriptors()`, `iser_login_rsp()`, `iser_task_rsp()`, `iser_task_rdma_init()/finalize()`.
- Dependencies: uses DMA mapping/registration helpers from `iser_memory.c`, send/post helpers from `iser_verbs.c`, and libiscsi task/session state such as `task->imm_count`, `task->unsol_r2t`, `conn->login_task`, `iscsi_itt_to_ctask()`.
- Integration role: translates iSCSI command semantics into iSER wire format by setting `ISER_RSV`/`ISER_WSV`, remote `rkey`/VA fields, immediate data SGEs, and login receive buffer posting. Completion handlers feed PDUs back to `iscsi_iser_recv()` and recycle buffers.
- Risks and study notes: `iser_reg_desc_get_fr()` is used without an obvious empty-pool guard in this file’s callers; correctness depends on pool sizing elsewhere. `iser_check_remote_inv()` ties remote invalidation to task lookup by ITT, so stale/missing task state becomes a connection-failure path. `iser_ctrl_comp()` relies on pointer arithmetic from `desc` back to `struct iscsi_task`, which is fragile but explicitly justified by libiscsi private-data layout.
