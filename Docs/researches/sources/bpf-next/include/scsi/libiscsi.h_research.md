# Research: sources/bpf-next/include/scsi/libiscsi.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/libiscsi.h`
Purpose: core in-kernel iSCSI session/connection/task model used by transports and offload drivers. Important symbols are `struct iscsi_task`, `iscsi_conn`, `iscsi_session`, `iscsi_host`, task / TMF / session / connection state enums, pool helpers, and command/task mapping via `struct iscsi_cmd` embedded in `scsi_cmnd` private data. Dependencies include SCSI midlayer types, iSCSI wire protocol (`iscsi_proto.h`), transport class types, timers, workqueues, locks, refcounting, and FIFOs. Integration role: exposes host/session/connection setup and teardown, parameter plumbing, queueing, PDU completion, ITT lookup, task lifetime, and error-handler entry points used by transport implementations. Risks/study notes: locking hierarchy is documented (`eh_mutex` before session/recv locks; `frwd_lock` encloses `back_lock`), and many fields are stateful sequencing counters (`cmdsn`, `statsn`, `exp_statsn`) that must stay coherent; `ISCSI_TOTAL_CMDS_*`, ITT age bits, and task completion helpers are central for correctness.
