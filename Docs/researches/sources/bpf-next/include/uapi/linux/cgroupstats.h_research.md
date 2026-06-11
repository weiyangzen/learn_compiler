# Research: sources/bpf-next/include/uapi/linux/cgroupstats.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/cgroupstats.h`
Purpose: exports per-cgroup task-state counters over the taskstats/netlink machinery. Important symbols: `struct cgroupstats` and command/type/attribute enums `CGROUPSTATS_CMD_*`, `CGROUPSTATS_TYPE_*`, `CGROUPSTATS_CMD_ATTR_*`. Dependencies/integration: depends on `linux/taskstats.h` for command-space sharing; this header extends the taskstats generic-netlink protocol with cgroup-specific requests keyed by file descriptor. Risks/study notes: enums are explicitly append-only ABI; stats are snapshots derived from task states, so userspace should treat them as approximate state counts rather than accounting totals.
