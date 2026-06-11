# Research: sources/bpf-next/include/xen/xenbus.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/xenbus.h`
- Purpose: Linux XenBus driver framework and XenStore client API.
- Important symbols: `struct xenbus_watch`, `struct xenbus_device`, `struct xenbus_driver`, transaction type `xenbus_transaction`, filesystem/XenStore APIs (`xenbus_read/write/printf/gather/...`), watch registration helpers, ring/event-channel setup helpers, state transition `xenbus_switch_state`, and globals `xen_store_interface`, `xen_store_evtchn`.
- Dependencies/integration: bridges Linux device model with public XenBus/XenStore wire headers. Frontend/backend drivers register through `xenbus_register_frontend/backend`.
- Risks: callbacks run in process context but watch enqueue filtering can happen under spinlock. Device state, otherend state, and XenStore lifetime are asynchronous; consumers must handle disappearance and suspend/resume.
- Study notes: this is the main Linux integration layer above the smaller public `io/xenbus.h` state enum.
