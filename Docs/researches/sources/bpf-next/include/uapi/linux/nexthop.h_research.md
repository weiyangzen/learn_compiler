# Research: sources/bpf-next/include/uapi/linux/nexthop.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nexthop.h`
Purpose: netlink UAPI for nexthop objects and nexthop groups. Important symbols: `nhmsg`, `nexthop_grp`, weight helper, `NHA_*` top-level attrs, resilient-group/bucket/group-stats nested attr enums. Integration role: programs and dumps reusable nexthop objects, groups, blackholes, encapsulation, and hardware stats. Risks/study notes: nested attr schemas vary by object kind, and helper `nexthop_grp_weight()` shows wire encoding is stored as weight-1 split across two bytes.
