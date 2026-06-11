# Research: sources/bpf-next/tools/tracing/rtla/src/utils.c

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/utils.c`
- Purpose: shared utility layer for logging, parsing, scheduler setup, procfs/cgroup manipulation, CPU affinity management, DMA latency tuning, and optional cpuidle state control.
- Important symbols/config: parsers include `get_llong_from_str()`, `parse_cpu_set()`, `parse_stack_format()`, `parse_seconds_duration()`, `parse_ns_duration()`, `parse_prio()`, `parse_optional_arg()`, `strtoi()`; runtime helpers include `__set_sched_attr()`, `set_comm_sched_attr()`, `set_pid_cgroup()`, `set_comm_cgroup()`, `auto_house_keeping()`, `set_cpu_dma_latency()`; optional libcpupower block saves/restores idle-state disable flags per CPU.
- Dependencies/integration: depends on Linux `/proc`, cgroup v2 mount layout, scheduler syscalls, and optional `libcpupower`; widely used by timerlat argument parsing and workload setup.
- Risks/study notes: many helpers return simple 0/1 or `-1` without rich diagnostics; procfs scanning only checks process `comm`, not thread names under `/proc/<pid>/task`; `parse_ns_duration()` accepts colon-delimited suffixes to support SCHED_DEADLINE specs; cgroup helpers assume writable `cgroup.procs` under cgroup v2 only.
