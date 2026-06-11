# Research: sources/bpf-next/drivers/greybus/greybus_trace.h

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/greybus_trace.h`
- Purpose: declares Greybus tracepoints for messages, operations, connections, bundles, interfaces, modules, and host devices.
- Important symbols/config: event classes `gb_message`, `gb_operation`, `gb_connection`, `gb_bundle`, `gb_interface`, `gb_module`, `gb_host_device`; concrete events like `gb_message_submit`, `gb_operation_create`, `gb_hd_add`.
- Dependencies: `<linux/tracepoint.h>` and the forward-declared Greybus object types.
- Integration role: shared instrumentation surface used across core files for lifecycle and transport observability.
- Risks: no runtime logic here, but field layouts assume referenced structs remain compatible; trace output mixes host/device IDs and protocol fields, so correctness depends on callers passing fully initialized objects.
- Study notes: event coverage is broad enough to reconstruct most request lifecycles: creation, send, receive, cancel, completion, connection enable/disable, bundle/interface/module/host add/remove.
