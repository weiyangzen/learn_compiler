# Research: sources/bpf-next/tools/tracing/rtla/example/timerlat_load.py

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/example/timerlat_load.py`
- Purpose: example userspace workload that consumes the timerlat userspace FD and creates blocking I/O work so rtla can measure end-to-end response latency.
- Important symbols/config: positional `cpu`, optional FIFO `--prio`, opens `/sys/kernel/tracing/osnoise/per_cpu/cpuX/timerlat_fd` and `/dev/full`, loops on `timerlat_fd.read(1)` then `data_fd.read(20 * 1024 * 1024)`.
- Dependencies/integration: requires rtla/timerlat running with `-U` and permission to set affinity/scheduler.
- Risks/study notes: intentionally simple and blocking; all failure handling is userspace-side only, and it assumes the timerlat FD interface exists on the selected CPU.
