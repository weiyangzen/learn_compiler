# Research: sources/bpf-next/drivers/xen/xenbus/xenbus.h

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xenbus/xenbus.h`
- Purpose: private internal header for Xenbus implementation, exposing bus-type internals, request/reply tracking, watch events, and internal subsystem entry points.
- Important symbols: `struct xen_bus_type`, `enum xenstore_init`, `struct xs_watch_event`, `enum xb_req_state`, `struct xb_req_data`, globals like `xen_store_domain_type`, `xs_response_mutex`, `xs_reply_list`, `xb_write_list`, `xb_waitq`, `xb_write_mutex`, `xb_dev_generation_id`.
- Dependencies: Linux mutex/uio/list/waitqueue/kref, public Xenbus interfaces from `<xen/xenbus.h>`.
- Integration role: shared contract across `xenbus_client.c`, `xenbus_comms.c`, and probe files; notably it separates transport request state (`xb_req_data`) from device enumeration/bus logic (`xen_bus_type`).
- Risks: many internal APIs assume exact locking/queue semantics across files; this header exposes mutable globals that are central to xenstore transport correctness.
- Study notes: read this before the Xenbus `.c` files to decode terminology like “otherend”, request states, and bus roots/levels.
