# Research: sources/bpf-next/drivers/greybus/connection.c

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/greybus/connection.c`
Transport/state-machine core for Greybus connections. It allocates host cports, creates static/control/bundle/offloaded connections, enables them through host driver + SVC + control protocol handshakes, routes inbound data, manages active operations with kref/locks/workqueue, and tears connections down through flush/quiesce/shutdown/clear flows.

Important symbols are `_gb_connection_create`, `gb_connection_enable`, `gb_connection_enable_tx`, `gb_connection_disable*`, `greybus_data_rcvd`, shutdown helpers, and the operation-cancellation paths. Risks are mostly concurrency and lifecycle complexity: global and per-connection locking, multiple connection classes with different behavior, and long error unwinds around state transitions like `DISABLED -> ENABLED_TX/ENABLED -> DISCONNECTING -> DISABLED`.
