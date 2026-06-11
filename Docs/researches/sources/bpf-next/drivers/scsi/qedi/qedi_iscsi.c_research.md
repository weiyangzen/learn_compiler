# Research: sources/bpf-next/drivers/scsi/qedi/qedi_iscsi.c

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_iscsi.c`
- Purpose: core iSCSI transport implementation for `qedi`, bridging Linux SCSI/iSCSI class APIs to QLogic/QED offload operations. It owns session/connection lifecycle, endpoint connect/offload/disconnect flow, generic PDU transmit, stats, and recovery hooks.
- Important symbols:
  - `qedi_host_template` defines the SCSI host capabilities and error handlers.
  - `qedi_iscsi_transport` wires the driver into the iSCSI transport layer.
  - `qedi_session_create/destroy`, `qedi_conn_create/bind/start/destroy` manage software session/connection objects and per-command/login DMA resources.
  - `qedi_ep_connect`, `qedi_set_path`, `qedi_offload_work`, `qedi_iscsi_offload_conn`, `qedi_ep_disconnect` implement endpoint acquisition, path resolution, firmware offload, and teardown.
  - `qedi_task_xmit` splits management PDUs vs SCSI I/O; management PDUs use `gen_pdu` buffers and helpers like `qedi_send_iscsi_login`.
  - `qedi_start_conn_recovery`, `qedi_process_iscsi_error`, `qedi_process_tcp_error` are the async failure path.
- Dependencies/integration:
  - Depends heavily on the iSCSI core (`iscsi_session_setup`, `iscsi_conn_setup`, `iscsi_offload_mesg`, transport callbacks) and the lower QED firmware ops table (`qedi_ops`).
  - Uses endpoint/cid tables allocated in `qedi_main.c`, sysfs groups from `qedi_sysfs.c`, and constants/structs from `qedi_iscsi.h`.
  - DMA ownership is explicit: login buffers, BD tables, per-command SGE tables, and sense buffers are all coherent allocations.
- Risks:
  - `qedi_ep_connect()` logs invalid `sa_family` but does not abort immediately, so later setup can proceed with an incompletely initialized endpoint.
  - `qedi_mtask_xmit()` copies `task->data_count` into `gen_pdu.req_buf` without a visible local bounds check against `ISCSI_DEF_MAX_RECV_SEG_LEN`.
  - `qedi_calc_mss()` accepts `tcp_ts_en`/`vlan_en` but ignores them, so MSS does not account for TCP options or VLAN overhead despite related constants existing in the header.
  - `qedi_process_iscsi_error()` has `err_mask` hard-coded to `0`, so all known mapped errors become recovery-triggering “errors”; the warning path is effectively dead in this file.
  - State handling mixes exact-state comparisons with bitmask-style constants; correctness depends on state being treated as a single value in practice.
- Study notes:
  - Read this as a state machine around `qedi_endpoint.state` plus a resource-lifetime map: endpoint/SQ, login PDU DMA, command pool DMA, CID table binding.
  - The connect path is split across iSCSI userspace path resolution (`set_path`) and delayed firmware offload (`offload_work`), so endpoint establishment is intentionally multi-stage.
