# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/floating-point.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/elkhartlake/floating-point.json`
- Purpose: focused FP/divider event set for Elkhart Lake.
- Important symbols/configuration: `CYCLES_DIV_BUSY.FPDIV` tracks busy cycles, `MACHINE_CLEARS.FP_ASSIST` tracks microcode assists, and `UOPS_RETIRED.FPDIV` is a PEBS-capable retired FP-divide uop counter.
- Dependencies/integration: shares event-code space with broader machine-clear and uop-retirement events in other files; integrates into performance analysis for FP-heavy workloads or assist-path debugging.
- Risks: `CYCLES_DIV_BUSY.FPDIV` measures unit occupancy, not stall time, so it is easy to overinterpret. `MACHINE_CLEARS.FP_ASSIST` is explicitly not a count of FP operations.
- Study notes: this file is small but semantically important because it distinguishes throughput pressure, retirement count, and assist-path recovery costs.
