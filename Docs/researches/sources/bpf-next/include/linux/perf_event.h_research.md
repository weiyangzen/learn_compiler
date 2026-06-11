# Research: sources/bpf-next/include/linux/perf_event.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf_event.h`
- Central kernel-internal perf header: defines the PMU abstraction, perf event/context objects, sampling/output helpers, scheduler hooks, AUX tracing support, guest hooks, and many config-gated stubs.
- Important symbols include `struct pmu`, `struct perf_event`, `struct hw_perf_event`, `struct perf_event_context`, `struct perf_event_pmu_context`, `struct perf_cpu_context`, `struct perf_sample_data`, PMU capability/state flags, and the large API surface for registration, scheduling, sampling, and userspace interaction.
- Dependencies are extensive: arch perf headers, RCU, locks, timers, workqueues, static keys/calls, cgroups, security, tracing, BPF, and task-scheduler integration.
- Integration role: this is the core contract between architecture PMUs, software events, tracers, the scheduler, and `perf_event_open()` userspace state.
- Risks and study notes: concurrency is the dominant complexity here: `ctx->lock` vs `ctx->mutex`, RCU lifetimes, NMI/IRQ contexts, and group scheduling semantics are all intertwined. A good study path is `struct pmu` callbacks first, then `struct perf_event`, then the context hierarchy and sample-output helpers.
