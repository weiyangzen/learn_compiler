# Research: sources/bcc/examples/cpp/CPUDistribution.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/CPUDistribution.cc`
- Purpose: samples scheduler switches to accumulate per-CPU execution time over a fixed interval.
- Important symbols/deps: BPF maps `pid_to_cpu`, `pid_to_ts`, `cpu_time`; kprobe on `finish_task_switch`; userspace reads `cpu_time` hash and prints milliseconds per core.
- Integration/risk/study: demonstrates stateful BPF hash-map accounting; timing only covers observed switch intervals and can miss edge conditions around task lifetime/start state.
