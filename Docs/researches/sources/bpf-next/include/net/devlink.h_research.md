# Research: sources/bpf-next/include/net/devlink.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/devlink.h`
Purpose: the central driver API for the devlink control plane. Important symbols: port/rate/linecard/resource/dpipe/param/region/health/trap data structures, generic ID/name macros, `struct devlink_ops`, `struct devlink_port_ops`, explicit locking helpers (`devl_lock()` family), and the many register/create/report functions. Dependencies/integration: spans device model, net namespaces, firmware, netlink extack, flow offload, health reporting, traps, rate trees, reload/flash, and selftests; it is the main bridge between network drivers and userspace `devlink`. Risks/study notes: API breadth is the main risk: drivers must pair every register/create with the matching unregister/destroy, obey the split between locked `devl_*` and unlocked APIs, handle config-gated compatibility helpers, and preserve object lifetime across RCU, workqueues, and nested devlink relationships.
