# Research: sources/bpf-next/drivers/scsi/bnx2i/bnx2i_iscsi.c

Source group: `group-003191-9bb44fbe00ad`
Grouped report: `Docs/researches/groups/group-003191-9bb44fbe00ad_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_iscsi.c`
- Purpose: main QLogic/Broadcom `bnx2i` iSCSI offload transport glue. It binds libiscsi/SCSI midlayer objects to CNIC-backed TCP/iSCSI offload endpoints, DMA resources, and firmware work queue elements.
- Important symbols: `bnx2i_iscsi_transport` and `bnx2i_host_template` are the external registration surfaces; `bnx2i_adapter_ready()` gates most operations; SG/data-path helpers (`bnx2i_map_scsi_sg`, `bnx2i_setup_write_cmd_bd_info`, `bnx2i_task_xmit`) build BD tables and WQEs; CID/endpoint lifecycle is handled by `bnx2i_setup_free_cid_que`, `bnx2i_alloc_ep`, `bnx2i_ep_connect`, `bnx2i_ep_disconnect`, `bnx2i_tear_down_conn`; session/connection creation flows through `bnx2i_session_create`, `bnx2i_conn_create`, `bnx2i_conn_bind`, `bnx2i_conn_start`.
- Dependencies: kernel SCSI/libiscsi APIs, PCI DMA coherent allocations, CNIC socket/offload callbacks, wait queues/timers/completions, and the sysfs attribute group exported from `bnx2i_sysfs.c` via `bnx2i_dev_groups`.
- Integration role: this file is effectively the driver’s control plane and data-path submission layer. It allocates the HBA, exposes iSCSI transport callbacks, maps userspace/login PDUs and SCSI commands into firmware-facing descriptors, and manages endpoint state transitions from TCP connect through full feature phase and teardown.
- Risks: error unwinding is deep and stateful across DMA buffers, CID tables, queue-pair resources, timers, and connection state; multiple wait paths (`wait_event_interruptible*`) rely on timer-driven state changes and then flush signals; endpoint list searches cast `struct list_head *` directly to `struct bnx2i_endpoint *`, which creates hidden layout coupling to the `link` member; several behaviors depend on device-generation conditionals (`5708/5709/57710`) and module globals like `sq_size`, `rq_size`, `event_coal_div`.
- Study notes: trace three end-to-end paths separately: `ep_connect -> conn_bind -> conn_start` for bring-up, `task_xmit/mtask_xmit` for I/O submission, and `hw_ep_disconnect -> tear_down_conn -> free_ep` for cleanup. The BD-table handling is central to understanding write/immediate/unsolicited data layout.
