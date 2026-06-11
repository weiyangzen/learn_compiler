# Research: sources/bpf-next/arch/arm64/include/asm/arm_dsu_pmu.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/arm_dsu_pmu.h`
- Purpose: Low-level sysreg definitions and helpers for the Arm DynamIQ Shared Unit PMU.
- Important symbols: `CLUSTERPM*` sysreg encodings and helpers like `__dsu_pmu_read_pmcr`, `__dsu_pmu_select_counter`, `__dsu_pmu_set_event`, counter enable/interrupt helpers. Dependencies include `read_sysreg_s`/`write_sysreg_s` and build-bug macros. Risks/study notes: selection is stateful via `CLUSTERPMSELR_EL1`, so callers must assume helper ordering; invalid `pmceid` index intentionally triggers `BUILD_BUG()`.
