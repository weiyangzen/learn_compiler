# Research: sources/bpf-next/include/rdma/restrack.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rdma/restrack.h`
- Purpose: lightweight API for tracking RDMA kernel/user-visible resources so they can be counted, looked up by ID, and exported via netlink.
- Important symbols: `enum rdma_restrack_type` enumerates tracked object classes; `struct rdma_restrack_entry` stores ownership, type, exported ID, lifetime (`kref`, `completion`), and opt-out state (`no_track`); `RESTRACK_DD` is an `xarray` mark for driver-specific details.
- Dependencies/integration: tied to `ib_device`, `xarray`, tasks/scheduler structs, completion/kref, and nldev/netlink helpers like `rdma_nl_put_driver_*`.
- Risks: users can suppress publication with `rdma_restrack_no_track()`, so consumers must not assume the DB is complete; lifetime is split between `valid`, reference counting, and completion, which is easy to misuse in destroy paths.
- Study notes: this file is API surface only; real behavior lives in the add/del/get/put implementations elsewhere. Track how drivers populate `task`, `kern_name`, `user`, and `id`.
