# Research: sources/bcc/libbpf-tools/syscount.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/syscount.bpf.c`
eBPF syscall counter/latency collector. `sys_enter` optionally stores start timestamps in `start`; `sys_exit` filters by cgroup/PID/failure/errno, then aggregates into `data` either by syscall number or by process PID and optionally adds latency. Key controls live in rodata (`filter_cg`, `count_by_process`, `measure_latency`, `filter_failed`, `filter_errno`, `filter_pid`); one risk is that `start` entries are never deleted after use, so the latency path keeps per-thread timestamps around until overwritten.
