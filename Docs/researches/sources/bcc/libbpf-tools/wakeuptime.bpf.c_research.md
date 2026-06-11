# Research: sources/bcc/libbpf-tools/wakeuptime.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/wakeuptime.bpf.c`
eBPF blocked-time aggregator keyed by waker kernel stack. It records off-CPU start timestamps on `sched_switch`, computes blocked time when `sched_wakeup` fires, filters by PID/time bounds/user-thread-only mode, captures a kernel stack id into `stackmap`, and accumulates total blocked nanoseconds in `counts`. The integration model is stack-centric rather than event-stream-centric: user space reads maps after the run instead of consuming perf events.
