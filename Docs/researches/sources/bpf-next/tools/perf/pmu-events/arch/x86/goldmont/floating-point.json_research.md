# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/floating-point.json

Source group: `group-004483-b0813b8ec096`
Grouped report: `Docs/researches/groups/group-004483-b0813b8ec096_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmont/floating-point.json`
- Purpose: Goldmont floating-point PMU alias table, focused on divide-unit occupancy, FP assists, and retired FP divide uops.
- Important symbols/configuration: `CYCLES_DIV_BUSY.FPDIV` (`0xCD`) is a busy-cycle counter, `MACHINE_CLEARS.FP_ASSIST` (`0xC3`) captures pipeline clears caused by FP assists, and `UOPS_RETIRED.FPDIV` (`0xC2`) is PEBS-capable (`PEBS: "2"`).
- Dependencies: standard core PMU support plus PEBS for the retired divide event.
- Integration role: narrow supplemental file for FP-path diagnosis; especially useful when distinguishing long-latency divide pressure from exceptional/assist-driven stalls.
- Risks: the file is intentionally small, so it does not provide broader SIMD/FP throughput coverage; users may overread it as “all FP events.” `MACHINE_CLEARS.FP_ASSIST` is disruptive-pipeline behavior, not raw FP instruction volume.
- Study notes: combine the three events conceptually as cause/effect: divide demand (`UOPS_RETIRED.FPDIV`), divider occupancy (`CYCLES_DIV_BUSY.FPDIV`), and exceptional slow-path recovery (`MACHINE_CLEARS.FP_ASSIST`).
