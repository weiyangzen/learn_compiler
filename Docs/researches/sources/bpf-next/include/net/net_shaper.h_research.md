# Research: sources/bpf-next/include/net/net_shaper.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/net_shaper.h`
Purpose: generic NIC hardware traffic-shaper object model and ops. Important symbols are binding/handle/shaper structs, `enum net_shaper_binding_type`, and `net_shaper_ops` callbacks for grouping, set/delete, and capability queries. Dependencies are UAPI net_shaper definitions plus netdevice/devlink/netlink extack types; integration role is the abstraction through which devices expose queue/node shaping to the networking core. Risks/study notes: “zeroed means unset” is part of the API contract; scope/parent/leaf semantics are external and drivers must enforce capability constraints.
