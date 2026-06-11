# Research: sources/bpf-next/include/rdma/ib_cm.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_cm.h`
Purpose: complete public interface for the InfiniBand Connection Manager state machine and message exchange. Important symbols: enums for CM states/events/reject reasons/data size limits; event parameter structs (`ib_cm_req_event_param`, `rep`, `rej`, `sidr`, etc.); user callback `ib_cm_handler`; object `struct ib_cm_id`; and operation APIs for create/destroy, listen, send `REQ/REP/RTU/DREQ/DREP/REJ/MRA/SIDR`, notify, and QP attr initialization. Dependencies/integration: sits on top of MAD and SA path records and beneath ULPs needing IB CM semantics; SGID attribute pointers show RoCE-aware integration. Risks are complex stateful sequencing, many packed bitfield-ish semantic limits in private-data sizes and timeout/retry fields, and lifetime constraints explicitly documented for callbacks and `cm_id` destruction; study note: this header is effectively the CM protocol contract and worth mapping as a state/event matrix.
