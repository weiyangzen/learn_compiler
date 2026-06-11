# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_async_fd.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_async_fd.c`
- Purpose: defines the async-event FD object type and its allocation/release behavior.
- Important symbols: `UVERBS_HANDLER(UVERBS_METHOD_ASYNC_EVENT_ALLOC)` initializes the event file after FD object creation; `uverbs_async_event_destroy_uobj()` unregisters the event handler and injects `IB_EVENT_DEVICE_FATAL` on driver removal; `uverbs_async_event_release()` delays queue cleanup until FD release so fatal-device events can still be observed.
- Dependencies/config: uses `ib_uverbs_init_async_event_file()`, `ib_unregister_event_handler()`, and `uverbs_async_event_fops` from `uverbs_main.c`.
- Integration role: provides the async event FD object used by CQ/QP/SRQ/WQ creation paths when userspace wants asynchronous event delivery.
- Risks: lifetime is intentionally unusual: queue cleanup is deferred to `release()`, not just uobject destroy, to preserve final fatal-event semantics.
- Study notes: important for understanding why many object create handlers store `event_file` references and why disassociation paths still try to signal `IB_EVENT_DEVICE_FATAL`.
