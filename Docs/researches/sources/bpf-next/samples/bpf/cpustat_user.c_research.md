# Research: sources/bpf-next/samples/bpf/cpustat_user.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/cpustat_user.c`
Userspace companion for `cpustat_kern.c`: loads `*_kern.o`, attaches the first program, periodically reads `cstate_duration` and `pstate_duration`, and prints millisecond tables. It also injects synthetic idle/frequency events by changing CPU affinity and writing to `scaling_max_freq`, because otherwise long gaps in trace events skew statistics. Dependencies are libbpf, sysfs CPUFreq, scheduler affinity APIs, and the naming convention `argv[0]_kern.o`. Risks are platform specificity (`MAX_CPU=8`, hard-coded sysfs frequencies including a suspicious `"12000000"` string), only attaching one discovered program explicitly, and limited error checking on map reads.
