# Research: sources/bpf-next/drivers/scsi/qedi/qedi.h

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi.h`
Purpose: primary shared header for the iSCSI offload driver, defining driver-wide constants, core structs, queue formats, tracing records, and adapter context.

Important symbols/configuration:
- Mode constants: `QEDI_MODE_NORMAL/RECOVERY/SHUTDOWN`.
- Scale limits: `QEDI_MAX_ISCSI_TASK`, `QEDI_MAX_ISCSI_CONNS_PER_HBA`, `MAX_OUTSTANDING_TASKS_PER_CON`, `QEDI_BDQ_NUM`, `QEDI_BDQ_BUF_SIZE`.
- Queue/resource structs: `qedi_glbl_q_params`, `global_queue`, `qedi_fastpath`, `iscsi_cid_queue`, `qedi_bdq_buf`.
- Main adapter state: `struct qedi_ctx`, containing QED device handles, queues, LL2/UIO state, task maps, workqueues, tracing buffers, offload counts, stats lock.
- Tracing/logging structure: `qedi_io_log`.
- Inline helper: `qedi_get_task_mem()`.

Dependencies:
- Pulls in SCSI transport, libiscsi, UIO, QED iSCSI/LL2 interfaces, driver debug/version/NVM headers.

Integration role:
- Central ABI between source files. The fields in `qedi_ctx` explain how other compilation units share ownership of connections, queues, interrupts, and recovery state.

Risks:
- `qedi_ctx` is large and highly mutable; many flags/locks imply concurrency complexity.
- Some numeric limits are firmware-facing and correctness-critical; changing them without matching HSI/firmware expectations would be dangerous.

Study notes:
- Treat `qedi_ctx` as the top-level mental model.
- `task_idx_map`, `itt_map`, `cid_que`, and `global_queues` are key to understanding request/completion correlation.
