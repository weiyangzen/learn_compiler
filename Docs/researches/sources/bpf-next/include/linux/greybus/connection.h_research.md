# Research: sources/bpf-next/include/linux/greybus/connection.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/connection.h`
- Purpose: connection object model for Greybus CPorts and transport state.
- Important symbols/config: flag bits for CSD, no-flow-control, offloaded, control, high priority; state enum (`DISABLED`, `ENABLED_TX`, `ENABLED`, `DISCONNECTING`); `struct gb_connection` stores host/interface/bundle linkage, CPort IDs, handler, state/locks, workqueue, per-connection operations list, private data, and mode-switch marker.
- Dependencies/integration: created from host devices, interfaces, or bundles; functions manage enable/disable, mode switching, latency tagging, and inbound data dispatch via `greybus_data_rcvd()`.
- Risks: two IDs (`hd_cport_id`, `intf_cport_id`) and multiple state transitions make ordering subtle; flow control and offload behavior are flag-driven and transport-specific.
- Study notes: inline helpers clearly separate “static” connections (no interface), flow-control status, and private-data storage.
