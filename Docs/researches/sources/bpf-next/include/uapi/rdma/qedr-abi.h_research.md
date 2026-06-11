# Research: sources/bpf-next/include/uapi/rdma/qedr-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/qedr-abi.h`
QLogic qedr ABI defines ucontext flags for EDPM/DB-record modes, alloc-ucontext response limits, CQ/QP/SRQ create payloads, and a userspace-populated `qedr_user_db_rec` for doorbell recovery. Important symbols are `QEDR_ABI_VERSION`, `QEDR_DPM_TYPE_*`, and the various DB offset/ICID fields returned per queue. Integration role is exposing queue memory and doorbell-recovery plumbing; risks are dependence on provider-specific DPM modes and the shared-kernel/userspace ownership of DB recovery records.
