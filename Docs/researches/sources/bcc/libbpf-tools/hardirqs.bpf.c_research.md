# Research: sources/bcc/libbpf-tools/hardirqs.bpf.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/hardirqs.bpf.c`
BPF implementation for measuring hard IRQ handler execution time. It stores per-CPU start timestamps in a one-entry `BPF_MAP_TYPE_PERCPU_ARRAY`, accumulates either totals/max or log2 distributions in the `infos` hash keyed by IRQ name and optional CPU, and optionally gates tracing by cgroup and selected CPU. Both BTF tracepoints and raw tracepoints are provided; user space chooses which to autoload. Dependencies are `BPF_CORE_READ(action, name)` for IRQ names, `bits.bpf.h` for histogram bucketing, and the shared `irq_key/info` layout in `hardirqs.h`. Risks/study notes: start timing uses a single per-CPU slot, so nested IRQ timing behavior is intentionally simplistic; non-distribution mode updates counters non-atomically but per-event contention on a hash value is usually acceptable for aggregate stats.
