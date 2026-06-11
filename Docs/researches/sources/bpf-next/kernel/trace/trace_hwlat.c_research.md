# Research: sources/bpf-next/kernel/trace/trace_hwlat.c

Source group: `group-003950-7822989371c9`
Grouped report: `Docs/researches/groups/group-003950-7822989371c9_research.md`

## `sources/bpf-next/kernel/trace/trace_hwlat.c`
Purpose: implements the `hwlat` tracer, a hardware-latency detector that busy-loops with interrupts disabled, samples the local clock, records latency spikes, and optionally tracks NMI interference.

- Important symbols: global state `hwlat_data`, runtime thread state `struct hwlat_kthread_data`, sample record `struct hwlat_sample`; measurement path `get_sample()`; thread control `kthread_fn()`, `start_single_kthread()`, `start_per_cpu_kthreads()`, matching stop helpers; tracer hooks `hwlat_tracer_init()` / `hwlat_tracer_reset()`.
- Configuration/ABI details: defaults are `DEFAULT_SAMPLE_WINDOW`, `DEFAULT_SAMPLE_WIDTH`, `DEFAULT_LAT_THRESHOLD`; thread modes are `none`, `round-robin`, `per-cpu`; tracefs controls are `hwlat_detector/window`, `hwlat_detector/width`, and `hwlat_detector/mode`; tracer uses and updates `tracing_thresh` in nanoseconds while reporting microseconds.
- Dependencies: trace array/ring buffer core, kthreads, CPU affinity/cpumasks, optional CPU hotplug callbacks, tracefs min/max parameter helpers, local clock/sched clock behavior, and NMI callback hook `trace_hwlat_callback()`.
- Integration role: a standalone tracer that monopolizes CPU time to detect firmware/hardware stalls not attributable to Linux scheduling. It records `TRACE_HWLAT` events into the trace buffer and updates `tr->max_latency`.
- Risks: intentionally disruptive. It disables interrupts during sampling and should not run on production low-latency systems. Time accounting depends on local clock properties; the NMI timing path is skipped for generic sched clock because it is not NMI-safe. Thread-mode transitions while active are serialized with `trace_types_lock` and `hwlat_data.lock`.
- Study notes: key runtime model is “sample width” active spinning inside a larger “sample window” sleep cycle. `MODE_ROUND_ROBIN` migrates one thread across CPUs, while `MODE_PER_CPU` starts one sampler per allowed CPU and integrates with CPU hotplug.
