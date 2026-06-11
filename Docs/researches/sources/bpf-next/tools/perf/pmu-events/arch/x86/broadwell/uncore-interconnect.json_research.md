# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-interconnect.json

Source group: `group-004466-cb64872b90ae`
Grouped report: `Docs/researches/groups/group-004466-cb64872b90ae_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/uncore-interconnect.json`
- Purpose: uncore arbitration/interconnect tracking events for request allocation and occupancy in the ARB unit.
- Important symbols/configuration: families are `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_OCCUPANCY.*`, and `UNC_ARB_TRK_REQUESTS.*`. Occupancy events count per-cycle outstanding entries; request events count allocations. `DRD_DIRECT` isolates coherent data-read direct-data mode.
- Dependencies: uses uncore `ARB` PMU unit with `PerPkg=1`, limited counters (`0` or `0,1`), and sometimes `CounterMask=1` to turn occupancy into “cycles with at least one request.”
- Integration role: gives package-level visibility into interconnect/request-tracker pressure, complementing cache and core-memory events.
- Risks: occupancy counters and request-allocation counters measure different dimensions and should not be compared directly without normalization. The descriptions mix coherent and non-coherent traffic, so interpretation depends on which specific event is chosen.
- Study notes: this file is small but conceptually important because it exposes queueing/traffic pressure between cores and memory/uncore rather than local execution effects.
