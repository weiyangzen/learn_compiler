# Research: sources/bcc/examples/cpp/CGroupTest.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/CGroupTest.cc`
- Purpose: BCC C++ example tracing `vfs_open` only for tasks inside a specified cgroup.
- Important symbols/deps: embedded BPF uses `BPF_CGROUP_ARRAY(cgroup, 1)` and `cgroup.check_current_task(0)`; userspace uses `ebpf::BPF`, `get_cgroup_array`, and `attach_kprobe`, then streams `trace_pipe`.
- Integration/risk/study: demonstrates cgroup map integration rather than robust tooling; requires cgroup v2 path correctness and kernel debug tracing availability.
