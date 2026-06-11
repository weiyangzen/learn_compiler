# Research: sources/bpf-next/drivers/scsi/qedi/qedi_fw.c

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_fw.c`
Purpose: firmware-facing request/completion engine for iSCSI. It formats control/data tasks, processes solicited/unsolicited CQEs, manages cleanup/TMF flows, and maps SCSI scatter-gather buffers into firmware SGEs.

Important symbols/configuration:
- Completion handlers: `qedi_process_login_resp`, `qedi_process_text_resp`, `qedi_process_logout_resp`, `qedi_process_tmf_resp`, `qedi_scsi_completion`, `qedi_process_async_mesg`, `qedi_process_reject_mesg`, `qedi_process_nopin_mesg`.
- Fastpath dispatcher: `qedi_fp_process_cqes`.
- Send paths: `qedi_send_iscsi_login/logout/tmf/text/nopout`, `qedi_iscsi_send_ioreq`, `qedi_iscsi_cleanup_task`.
- Cleanup/recovery helpers: `qedi_cleanup_all_io`, `qedi_clearsq`, `qedi_abort_work`, `qedi_wait_for_cleanup_request`.
- SG/DMA helpers: `qedi_map_scsi_sg`, `qedi_split_bd`, `qedi_iscsi_map_sg_list`, `qedi_iscsi_unmap_sg_list`, `qedi_trace_io`.

Dependencies:
- Deeply tied to libiscsi task/session/connection objects, QED endpoint doorbells/WQEs, and HSI builders from `qedi_fw_api.c`.
- Uses adapter-global mappings like `cid_que.conn_cid_tbl`, task ID allocators, and BDQ buffers.

Integration role:
- This is the live protocol/data path between libiscsi SCSI tasks and firmware queues. `qedi_main`-style infrastructure is absent here; instead this file assumes the adapter, endpoints, and task contexts already exist and focuses on per-PDU/per-I/O operations.

Risks:
- Many list deletions are conditional because tasks may complete in competing contexts; list-state bugs are a major concern.
- Cleanup/TMF code mixes wait queues, workqueues, task states, and session locks; abort races are a prime study area.
- SG mapping has special cases for cached/slow SGLs and page-boundary splits; correctness depends on firmware expectations and buffer alignment.
- Unsolicited BDQ buffer recycling is manual and doorbell-driven.

Study notes:
- Read in this order: CQE dispatcher, control-PDU completions, SCSI completion, TMF/cleanup, then send-side formatting.
- `qedi_cleanup_all_io()` explains how the driver escalates from per-command cleanup to wider recovery.
- `qedi_trace_io()` shows what observability the driver retains for request/response CPU locality.
