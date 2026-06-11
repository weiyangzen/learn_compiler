# Research: sources/bpf-next/include/net/failover.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/failover.h`
Purpose: control structures and hooks for the net_failover master/slave mechanism. Important symbols: `struct failover_ops`, `struct failover`, `failover_register()`, `failover_unregister()`, `failover_slave_unregister()`. Dependencies/integration: coordinates a failover master netdevice with subordinate devices via lifecycle, link/name-change, and RX handler callbacks. Risks/study notes: ops and master device pointers are RCU-protected, so unregister ordering and frame-handler lifetime matter.
