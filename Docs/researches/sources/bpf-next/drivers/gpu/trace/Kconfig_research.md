# Research: sources/bpf-next/drivers/gpu/trace/Kconfig

Source group: `group-001850-3d57c64145e0`
Grouped report: `Docs/researches/groups/group-001850-3d57c64145e0_research.md`

## `sources/bpf-next/drivers/gpu/trace/Kconfig`
Adds `CONFIG_TRACE_GPU_MEM`, default `n`, for enabling GPU memory usage tracepoints. The help text frames it as profiling/Android-focused and notes that actual tracepoint availability varies by driver.

Integration-wise this gates the tracepoint object in `drivers/gpu/trace`. The visible risk is simply configuration mismatch: enabling the option does not guarantee every GPU driver emits meaningful events.
