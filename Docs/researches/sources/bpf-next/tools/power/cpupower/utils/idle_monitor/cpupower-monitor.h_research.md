# Research: sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.h

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/idle_monitor/cpupower-monitor.h`
Defines the monitor plugin ABI. Important types are `enum power_range_e`, `cstate_t` (either percentage or raw count provider), and `struct cpuidle_monitor` with register/start/stop/unregister callbacks plus flags like `needs_root`. It also provides `timespec_diff_us`, `print_overflow_err`, and an inline `bind_cpu`. Integration role is the contract shared by all monitor plugins and the dispatcher. Risks: interface is simple but loosely typed; plugins must self-manage allocation, per-CPU validity, and overflow behavior correctly.
