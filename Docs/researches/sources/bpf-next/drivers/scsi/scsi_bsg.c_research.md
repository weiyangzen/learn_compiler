# Research: sources/bpf-next/drivers/scsi/scsi_bsg.c

Source group: `group-003272-024deba5fe21`
Grouped report: `Docs/researches/groups/group-003272-024deba5fe21_research.md`

## `sources/bpf-next/drivers/scsi/scsi_bsg.c`
Purpose: SCSI BSG passthrough implementation for both classic `sg_io_v4` ioctl-style submission and modern `io_uring` command submission.

Important symbols/configuration: `struct scsi_bsg_uring_cmd_pdu` stores per-command state in `io_uring_cmd.pdu`; `scsi_bsg_uring_task_cb()` performs deferred unmap/copy-to-user/completion packaging; `scsi_bsg_uring_cmd_done()` schedules task work after request completion; `scsi_bsg_map_user_buffer()` maps either fixed or normal user buffers; `scsi_bsg_sg_io_fn()` is the synchronous path; `scsi_bsg_register_queue()` registers both handlers with `bsg_register_queue()`.

Dependencies: depends on block layer request allocation/execution, io_uring command APIs, SCSI command validation (`scsi_cmd_allowed()`), and the BSG UAPI layout (`bsg_scsi_res2_build`, `struct bsg_uring_cmd`, `struct sg_io_v4`).

Integration role: bridges userspace passthrough interfaces to `scsi_alloc_request()` and normal SCSI execution. It is queue-scoped, registered per `scsi_device`.

Risks: bidi commands are explicitly unsupported and warn once; user memory copy/mapping failures are late error paths that must free/unmap correctly; sense delivery differs between sync and io_uring paths but both depend on `CHECK CONDITION`; security-sensitive gate is `scsi_cmd_allowed()`.

Study notes: the io_uring path is structured around task_work because request teardown and user copies happen after end_io. That deferred ownership model is the key implementation detail.
