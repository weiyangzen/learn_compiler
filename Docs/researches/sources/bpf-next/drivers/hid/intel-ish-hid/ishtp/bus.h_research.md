# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.h

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ishtp/bus.h`
- Purpose: public internal header for the ISHTP bus layer.
- Important symbols: `struct ishtp_cl_device` and prototypes for client creation, message send, reset hooks, and receive dispatch.
- Integration role: consumed by transport, client, and driver code to interact with bus-visible client devices.
- Dependencies: kernel device model, Intel ISH client interface types.
- Risks: `struct ishtp_cl_device` exposes mutable internals such as `reference_count` and `event_cb`, so misuse outside the bus implementation could break lifecycle guarantees.
- Study notes: the header makes clear which symbols are intended as shared transport APIs versus purely local helpers hidden in `bus.c`.
