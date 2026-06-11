# Research: sources/bpf-next/include/net/netdev_rx_queue.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netdev_rx_queue.h`
Purpose: definition of per-RX-queue objects and lease/restart helpers. Important symbols are `struct netdev_rx_queue`, sysfs attribute wrapper `rx_queue_attribute`, queue index helpers, lease-direction enum, and lease/restart APIs. Dependencies include XDP, page-pool, RPS, sysfs/kobject, queue config, and tracker types; integration role is the runtime object the stack uses to attach NAPI/XDP/RPS/pool state to each RX queue. Risks/study notes: comments distinguish fields protected by the netdev ops lock; leased queues maintain cross-pointers between physical and virtual devices, so lifetime tracking is important.
