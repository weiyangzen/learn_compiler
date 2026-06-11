# Research: sources/bpf-next/arch/alpha/kernel/perf_event.c

Source group: `group-000678-a82547cd5dbd`
Grouped report: `Docs/researches/groups/group-000678-a82547cd5dbd_research.md`

## `sources/bpf-next/arch/alpha/kernel/perf_event.c`
Purpose: Alpha hardware PMU support for EV67-and-later CPUs, exposing perf events through `perf_event`.
Important symbols: `alpha_pmu_t`, per-CPU `cpu_hw_events`, EV67 event mappings/constraint checker, `alpha_pmu_add/del/start/stop/read`, `alpha_perf_event_irq_handler`, `init_hw_perf_events`.
Dependencies/integration: uses PAL `wrperfmon`, Alpha HWRPB CPU type discovery, Linux perf core, and hooks into the generic Alpha performance interrupt path via `perf_irq`.
Risks/study notes: only a narrow event set is supported; pairing/placement constraints between counters are explicit and non-trivial; overflow accounting is software-heavy because Alpha PMCs do not provide the usual spare guard bits other ports use.
