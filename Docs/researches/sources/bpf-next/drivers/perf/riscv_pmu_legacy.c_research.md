# Research: sources/bpf-next/drivers/perf/riscv_pmu_legacy.c

Source group: `group-002972-75f519044d10`
Grouped report: `Docs/researches/groups/group-002972-75f519044d10_research.md`

## `sources/bpf-next/drivers/perf/riscv_pmu_legacy.c`
- Purpose: compatibility backend that adapts legacy RISC-V fixed counters (`cycle`, `instret`) to the generic `riscv_pmu` framework.
- Important symbols/config: fixed counter indexes are `RISCV_PMU_LEGACY_CYCLE = 0` and `RISCV_PMU_LEGACY_INSTRET = 2`. Only `PERF_TYPE_HARDWARE` events for `PERF_COUNT_HW_CPU_CYCLES` and `PERF_COUNT_HW_INSTRUCTIONS` are accepted.
- Backend behavior: no real start/stop or reload support. `pmu_legacy_ctr_start()` only snapshots current CSR state into `prev_count`; reads come from `CSR_CYCLE[/H]` and `CSR_INSTRET[/H]`; width is hardcoded to 63 per SBI wording.
- Integration role: allocates a generic `riscv_pmu`, fills hook table, marks PMU capabilities as `NO_INTERRUPT` and `NO_EXCLUDE`, and registers the PMU as `"cpu"` with type `PERF_TYPE_RAW`. Initialization is late and skipped if SBI PMU already claimed the platform via `riscv_pmu_legacy_skip_init()`.
- Dependencies: platform-device self-registration, generic riscv PMU helpers, CSR readers.
- Risks/study notes: comments explicitly say this path is limited and slated for removal. Because counters cannot be stopped or preset, sampling and precise filtering are effectively unsupported; only delta reads on always-running fixed counters are meaningful.
