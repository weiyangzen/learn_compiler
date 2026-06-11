# Research: sources/bpf-next/drivers/perf/arm_pmu_platform.c

Source group: `group-002969-bba9da7bb979`
Grouped report: `Docs/researches/groups/group-002969-bba9da7bb979_research.md`

## `sources/bpf-next/drivers/perf/arm_pmu_platform.c`
- Purpose: DT/platform-device probe shim for CPU PMUs. It parses IRQ topology/affinity, selects an init function from OF match data or a CPU-ID probe table, requests IRQs, then delegates registration to the generic ARM PMU core.
- Important symbols/config: `pmu_parse_irqs()` handles `platform_irq_count()`, single percpu-devid IRQ fast path, `interrupt-affinity` parsing, and `PERF_PMU_CAP_NO_INTERRUPT` when no IRQs exist; `probe_current_pmu()` matches `read_cpuid_id()` against `pmu_probe_info`.
- Dependencies/integration: consumes `struct arm_pmu` from `armpmu_alloc()`, fills per-CPU `hw_events->irq`, then calls `armpmu_request_irq()` and `armpmu_register()`; DT properties used here are `interrupt-affinity` and `secure-reg-access`.
- Risks/study notes: missing `interrupt-affinity` falls back to positional guessing, which is explicitly fragile; mixed SPI/PPI or duplicate CPU IRQ assignments are hard failures; arm64 ignores `secure-reg-access`, so backend behavior can differ across architectures even with the same DT binding.
