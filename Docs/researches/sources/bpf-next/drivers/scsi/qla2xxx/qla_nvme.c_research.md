# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_nvme.c

Source group: `group-003264-fc1718bd2f34`
Grouped report: `Docs/researches/groups/group-003264-fc1718bd2f34_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_nvme.c`

- Purpose: NVMe/FC transport integration for qla2xxx. It registers local/remote NVMe FC ports, allocates hardware queues, submits NVMe FCP and LS IOCBs, handles aborts and completion lifetimes, and passes unsolicited NVMe LS traffic up to the transport.
- Important symbols: `qla_nvme_fc_transport` is the callback table exported to `nvme-fc`. Registration flows are `qla_nvme_register_hba()` and `qla_nvme_register_remote()`. Queue creation is `qla_nvme_alloc_queue()`. Command submission is `qla_nvme_post_cmd()` backed by `qla2x00_start_nvme_mq()`. LS request/response handling uses `qla_nvme_ls_req()`, `qla_nvme_xmt_ls_rsp()`, `qla_nvme_ls_abort()`, and `qla_nvme_fcp_abort()`. Unsolicited LS ingress is handled by `qla2xxx_process_purls_iocb()` and `qla2xxx_process_purls_pkt()`.
- Dependencies: gated by `CONFIG_NVME_FC`; depends on `linux/nvme-fc.h` transport APIs, qla SRB/QPair infrastructure, DMA sync helpers, workqueues, krefs, and existing FC port/session tracking.
- Integration role: this file is the bridge between qla2xxx FC session state and Linux NVMe/FC transport objects. It maps remote FC ports into `nvme_fc_remote_port`, converts NVMe requests into firmware IOCBs, and returns completion/abort results back through NVMe transport callbacks.
- Risks: lifetime management is the hard part. `sp`, `priv`, and unsolicited `uctx` are shared across interrupt/workqueue/abort paths and protected with `cmd_lock` plus `kref`. Abort behavior depends on firmware return codes and optional “wait for ABTS completion” policy. Queue index remapping intentionally collapses admin queue and first I/O queue onto index 0.
- Study notes: follow one FCP request end-to-end through `qla_nvme_post_cmd()` -> `qla2x00_start_nvme_mq()` -> completion `qla_nvme_sp_done()` -> `qla_nvme_release_fcp_cmd_kref()`. For control-plane behavior, read LS request/response code next, then unsolicited PURLS handling.
