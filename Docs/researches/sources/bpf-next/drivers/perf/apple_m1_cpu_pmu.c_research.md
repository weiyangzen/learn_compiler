# Research: sources/bpf-next/drivers/perf/apple_m1_cpu_pmu.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/apple_m1_cpu_pmu.c`
Purpose: ARM PMU backend for Apple M1/M2-family proprietary CPU PMUs, exposing them through the standard perf ARM PMU framework.

Important symbols/configuration: `M1_PMU_NR_COUNTERS=10`; a large `enum m1_pmu_events` captures known event codes plus synthetic filter bits in `config_base`; `m1_pmu_event_affinity[]` constrains which counters can count which events; `m1_pmu_perf_map` and `m1_pmu_pmceid_map` translate generic perf/PMUv3 events to Apple event IDs. Low-level helpers read/write Apple-specific system registers (`SYS_IMP_APL_*`), configure enable bits, PMIs, privilege filters, and event selectors. `m1_pmu_init()` fills an `arm_pmu` with Apple-specific implementations; four init variants distinguish Icestorm/Firestorm (47-bit effective counters) vs Blizzard/Avalanche (63-bit effective counters).

Dependencies: ARM perf core (`arm_pmu_device_probe`, `armpmu_*` helpers), Apple-specific sysreg definitions in `<asm/apple_m1_pmu.h>`, DT compatibles, and virtualization mode checks like `is_kernel_in_hyp_mode()`.

Integration role: plugs proprietary Apple PMUs into the generic ARM perf stack while preserving per-core-type naming and event constraints.

Risks: event knowledge is explicitly incomplete/experimental; hardcoded affinity tables are central to correctness; counters 0 and 1 are special/fixed; overflow handling assumes all active counters need refresh on any PMI; filtering guest/host modes depends on hypervisor mode and rejects unsupported exclusion patterns.

Study notes: the most important logic is the split between event mapping, counter-affinity allocation, and sysreg programming. The comments are unusually informative and worth treating as part of the design.
