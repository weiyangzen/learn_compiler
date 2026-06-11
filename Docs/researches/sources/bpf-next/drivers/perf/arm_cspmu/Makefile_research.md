# Research: sources/bpf-next/drivers/perf/arm_cspmu/Makefile

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_cspmu/Makefile`
- Purpose: object build wiring for the CoreSight PMU generic module and vendor backends.
- Important symbols/configuration: `arm_cspmu_module.o` aggregates `arm_cspmu.o`; `nvidia_cspmu.o` and `ampere_cspmu.o` are separate modules gated by their config symbols.
- Dependencies/integration: vendor backends are not linked into the generic object; they register themselves dynamically against the generic driver’s match table.
- Risks/constraints: module separation means probe may defer until backend module loads; that behavior is expected by `request_module_nowait()` in the generic driver.
- Study notes: this layout matches the backend registration API in `arm_cspmu.c`.
