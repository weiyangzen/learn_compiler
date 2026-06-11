# Research: sources/bpf-next/drivers/net/netdevsim/fib.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/fib.c`
Implements netdevsim’s simulated FIB/nexthop offload plane: `nsim_fib_data` owns per-resource accounting, FIB and nexthop rhashtables, notifier blocks, workqueues, and debugfs fault knobs. Key paths are IPv4/IPv6 route tracking (`nsim_fib4_*`, `nsim_fib6_*`), asynchronous notifier queuing via `nsim_fib_event_schedule_work()`, resource occupancy reporting through devlink, and nexthop accounting including resilient-group bucket simulation. Dependencies are Linux FIB/fib6/nexthop notifier APIs, devlink resources, debugfs, and workqueue/locking primitives; integration is as a test double for offload success/failure, hardware flags, and inconsistent-dump recovery. Risks/study notes: accounting is split between notifier-time precharge and worker-time rollback, so replacements/deletes need careful tracing; IPv6 multipath uses grouped `fib6_info` references; several debugfs booleans intentionally inject failures (`fail_route_offload`, `fail_route_delete`, resilient/bucket replacement flags).
