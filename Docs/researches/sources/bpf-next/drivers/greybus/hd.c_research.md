# Research: sources/bpf-next/drivers/greybus/hd.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/hd.c`
- Purpose: common host-device abstraction layer sitting above transport drivers and below SVC/modules/connections.
- Important symbols/config: global `gb_hd_bus_id_map`; `gb_hd_create()`, `gb_hd_add()`, `gb_hd_del()`, `gb_hd_shutdown()`, `gb_hd_output()`; CPort reserve/allocate/release helpers; device type `greybus_hd_type`.
- Dependencies: `ida`, generic device core, `greybus_bus_type`, `gb_svc_create()/add()/del()/put()`, tracepoints exported from `greybus_trace.h`.
- Integration role: wraps a transport-provided `struct gb_hd_driver` and creates the Greybus-visible host device plus its SVC connection.
- Risks: creation hard-fails if mandatory transport callbacks `message_send` or `message_cancel` are missing; buffer size and CPort count are strictly validated; failure after `device_add()` but before usable SVC only unwinds via `device_del()`.
- Study notes: `gb_hd_create()` allocates `sizeof(*hd) + driver->hd_priv_size`, so transport-private state is embedded directly after `struct gb_host_device`.
