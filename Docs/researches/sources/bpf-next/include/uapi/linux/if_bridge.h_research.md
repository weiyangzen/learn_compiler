# Research: sources/bpf-next/include/uapi/linux/if_bridge.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_bridge.h`
Purpose: Large bridge UAPI covering legacy `brctl` ioctls, rtnetlink AF-spec bridge attrs, VLAN DB, MDB, MRP, CFM, MST, querier info, and bridge stats.
Important symbols: legacy `BRCTL_*`, bridge state constants, bridge info structs, `IFLA_BRIDGE_*` attr namespaces, VLAN flags and structs, MRP/CFM/MST nested enums/structs, MDB schemas, xstats structs, and boolean option infrastructure `br_boolopt_multi`.
Dependencies/integration: Includes Ethernet and IPv6 headers; this is the main schema header for bridge-related netlink and old ioctl tooling.
Risks/study notes: This file defines many nested netlink attribute trees; correct scoping of nested enums is critical. It also contains both deprecated `brctl` ABI and modern rtnetlink ABI, so userspace must not conflate them.
