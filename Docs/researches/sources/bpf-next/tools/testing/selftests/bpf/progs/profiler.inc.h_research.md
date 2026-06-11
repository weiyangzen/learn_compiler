# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.inc.h

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/profiler.inc.h`
Purpose: main profiler implementation shared by three compile variants. It defines config-backed macros, compatibility shims for kernel struct layout drift, maps (`data_heap`, `events`, kill cache, stats, allowlists), many helpers for cgroup/path/ancestor population, and probes for sysctl writes, kill, exec, file open/link/symlink, and fork that emit perf events. Dependencies are extensive: CO-RE reads, experimental helpers/macros, perf output, map-backed allowlists, and optional cgroup-v1 resolution; risks are buffer-length accounting, kernel-layout compatibility branches, and complex payload packing.
