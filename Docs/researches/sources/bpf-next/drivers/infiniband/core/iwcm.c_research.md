# Research: sources/bpf-next/drivers/infiniband/core/iwcm.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iwcm.c`
- Purpose: kernel iWARP CM implementation: CM ID creation, connect/listen/accept/reject/disconnect flows, provider event marshaling, and port-mapper interaction.
- Important symbols/configuration: state machine around `enum iw_cm_state`; ordered workqueue `iwcm_wq`; preallocated `struct iwcm_work`; sysctl `net/iw_cm/default_backlog`; netlink callback table `iwcm_nl_cb_table`.
- Dependencies: provider `iw_*` ops in `ib_device_ops` (`iw_connect`, `iw_accept`, `iw_get_qp`, `iw_create_listen`, `iw_destroy_listen`, `iw_reject`, ref ops), iWARP port mapper helpers, RDMA netlink, QP modification helpers.
- Integration role: sits between iWARP providers and CM consumers. Providers raise events through `cm_event_handler()`, which queues them so client callbacks can sleep or call back into CM safely. Active and passive connection setup both run through this state machine.
- Risks: many `BUG()` / `BUG_ON()` assertions on unexpected states; invalid provider event ordering will crash. Destroy/disconnect paths depend on `IWCM_F_CONNECT_WAIT` wakeups and refcounted queued events to avoid UAF. Work item preallocation means backlog sizing matters for interrupt-context reliability.
- Study notes: event flow is `cm_event_handler()` -> `cm_work_handler()` -> `process_event()`. Passive connection requests clone a new `iw_cm_id`; active and passive established handling both clear `CONNECT_WAIT` before invoking user callbacks to avoid deadlocks.
