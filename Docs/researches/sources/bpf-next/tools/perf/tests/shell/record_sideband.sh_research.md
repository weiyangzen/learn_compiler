# Research: sources/bpf-next/tools/perf/tests/shell/record_sideband.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/record_sideband.sh`
Checks sideband MMAP event capture in CPU-wide recording. `can_cpu_wide` probes recordability per CPU; `test_system_wide_tracking` records on CPU 0 while workload is pinned to CPU 1, then ensures `perf script --show-mmap-events -C 1` still shows MMAPs. Dependencies are CPU-wide recording, `taskset`, and sideband event generation. Integration role is narrow validation that tracking/sideband data is not limited to the exact traced CPU. Risk is topology/CPU availability dependence.
