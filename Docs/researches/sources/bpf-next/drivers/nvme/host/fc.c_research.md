# Research: sources/bpf-next/drivers/nvme/host/fc.c

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/fc.c`

Purpose: host-side NVMe/FC transport implementation. It bridges NVMe core and a Fibre Channel LLDD via `struct nvme_fc_port_template` callbacks, owns FC local/remote port objects, creates FC-NVMe associations/connections, and drives request/timeout/error-recovery paths.

Important symbols/configuration:
- Core objects: `nvme_fc_lport`, `nvme_fc_rport`, `nvme_fc_ctrl`, `nvme_fc_queue`, `nvme_fc_fcp_op`, `nvmefc_ls_req_op`, `nvmefc_ls_rcv_op`.
- State/flags: queue bits `NVME_FC_Q_CONNECTED` / `NVME_FC_Q_LIVE`, controller bits `ASSOC_ACTIVE` / `ASSOC_FAILED` / `FCCTRL_TERMIO`, FCP op states `FCPOP_STATE_*`.
- Defaults: `NVME_FC_DEFAULT_DEV_LOSS_TMO`, `NVME_FC_DEFAULT_RECONNECT_TMO`, `FCNVME_TRADDR_LENGTH`.
- Transport registration: `nvme_fc_transport` with `.create_ctrl = nvme_fc_create_ctrl`; module init also registers a synthetic `fc` class/device for uevents and sysfs attributes.

Dependencies:
- NVMe host core and fabrics helpers from `nvme.h` / `fabrics.h`.
- FC/NVMe UAPI structs from `linux/nvme-fc*.h`, `uapi/scsi/fc/*`.
- LLDD-supplied callbacks such as `ls_req`, `ls_abort`, `fcp_io`, `fcp_abort`, `create_queue`, `delete_queue`, `xmt_ls_rsp`, `map_queues`.
- blk-mq tagsets and request lifecycle hooks.

Integration role:
- Port management: `nvme_fc_register_localport` / `nvme_fc_register_remoteport` create resumable FC objects with kref + ida numbering; unregister paths mark objects `FC_OBJSTATE_DELETED` and trigger device-loss or deletion callbacks.
- Link service handling: synchronous/asynchronous LS send paths build FC-NVMe create/disconnect requests, validate ACC/RJT payloads, and receive/dispatch inbound LS requests through `lsrcv_work`.
- I/O path: blk-mq ops initialize per-request FC IU state, map data/response DMA, submit via LLDD `fcp_io`, translate completions in `nvme_fc_fcpio_done`, and escalate transport-level failures to controller reset.
- Recovery: transport errors, remote-port loss, disconnect LS, and timeouts converge on association teardown/reconnect logic through `nvme_fc_error_recovery`, `nvme_fc_delete_association`, and delayed `connect_work`.

Risks:
- Very high concurrency complexity: global and per-rport/per-ctrl locks, workqueues, krefs, list membership, and queue teardown all interact.
- I/O abort completion accounting depends on `FCCTRL_TERMIO`, `iocnt`, and `ioabort_wait`; mistakes here would deadlock resets or leak aborted requests.
- LS receive/send paths rely on precise payload validation and deferred response transmission during disconnect handling.
- `NULL` DMA device support is intentionally special-cased for loopback-style drivers; real hardware paths must tolerate both branches correctly.

Study notes:
- Best reading order is port registration -> controller allocation/init -> association creation -> blk-mq request path -> teardown/reconnect.
- `nvme_fc_create_association` and `nvme_fc_delete_association` are the transport lifecycle centerpieces.
- The file exposes LLDD-facing symbols (`EXPORT_SYMBOL_GPL`) and also acts as the NVMe-fabrics transport plugin.
