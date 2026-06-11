# Research: sources/bpf-next/tools/include/uapi/linux/taskstats.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/taskstats.h`
- Purpose: netlink ABI for per-task accounting and delay statistics returned on demand or at task exit.
- Important symbols: `TASKSTATS_VERSION 17`, `TS_COMM_LEN`, large append-only `struct taskstats`, generic-netlink command/type/attribute enums, `TASKSTATS_GENL_NAME`.
- Dependencies: `<linux/types.h>`, `<linux/time_types.h>`.
- Integration role: consumed by accounting/observability tools via generic netlink to retrieve task or thread-group execution, I/O, delay, and binary identity stats.
- Risks: struct is versioned by append-only growth and alignment comments must be respected; many counters are only meaningful if delay accounting is enabled; time units vary (`usec`, `nsec`, seconds).
- Study notes: comments annotate version cut points, which helps explain sparse historical field grouping; `TASKSTATS_TYPE_AGGR_*` wrap ID plus stats.
