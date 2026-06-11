# Research: sources/bpf-next/include/linux/perf/riscv_pmu.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf/riscv_pmu.h`
- RISC-V PMU driver interface layered on perf core.
- Important symbols are `RISCV_MAX_COUNTERS`, the SBI/legacy platform names, config flags, `struct cpu_hw_events`, `struct riscv_pmu`, and helpers like `riscv_pmu_start()`, `riscv_pmu_event_set_period()`, and SBI discovery APIs.
- Dependencies include `linux/perf_event.h`, ptrace, and IRQ support, gated by `CONFIG_RISCV_PMU`.
- Integration role: SBI-backed or legacy PMU drivers implement counter allocation, mapping, width handling, and IRQ processing through `struct riscv_pmu`; perf sees a normal `struct pmu`.
- Risks and study notes: the fixed 64-counter ceiling is only a software maximum, so implementations must mask actual hardware capabilities carefully. The snapshot shared-memory fields add extra synchronization/state-management complexity beyond simple CSR-based counters.
