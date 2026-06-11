# Research: sources/bpf-next/tools/lib/thermal/events.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/events.c`
Purpose: event-path netlink client dispatching asynchronous thermal generic-netlink events into user callbacks. Important symbols: process-global `enabled_ops[]`, `handle_thermal_event()`, `thermal_events_ops_init()`, `thermal_events_handle()`, `thermal_events_fd()`, `thermal_events_init/exit`. Dependencies/integration: depends on `thermal_nl` transport and callback tables in `struct thermal_ops.events`; intended for event-loop integration through the returned fd. Risks/study notes: `enabled_ops[]` is global rather than per-handler, so multiple handlers with different callback sets would interfere with each other; callback dereferences assume the corresponding function pointer is valid when the bit is enabled.
