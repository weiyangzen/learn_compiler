# Research: sources/bpf-next/include/net/gen_stats.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/gen_stats.h`
- Purpose: generic queueing/netlink statistics export helpers for traffic-control code.
- Important symbols: `struct gnet_stats_basic_sync` is the synchronized byte/packet counter primitive; `struct gnet_dump` carries netlink serialization context; estimator lifecycle helpers are declared via `gen_*_estimator`.
- Dependencies/integration: depends on rtnetlink/pkt_sched/gen_stats UAPI types and `u64_stats_sync`; intended for qdisc/class/action stats reporting paths.
- Risks/study notes: the header explicitly distinguishes stack-local unsynchronized stats from shared stats requiring helper APIs; callers must match copy/add/update paths correctly to avoid torn reads.
