# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/floating-point.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/floating-point.json`
Small FP-focused extension: FP divider busy cycles, FP-assist machine clears, and retired FP divide uops. It depends on the broader pipeline families (`CYCLES_DIV_BUSY.*`, `MACHINE_CLEARS.*`, `UOPS_RETIRED.*`) and is useful because it separates busy-time, assist-pathology, and retire counts; note the lower `SampleAfterValue` on `MACHINE_CLEARS.FP_ASSIST`, which suggests intentionally different sampling cadence.
