# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/floating-point.json

Source group: `group-004485-f9b06812c13c`
Grouped report: `Docs/researches/groups/group-004485-f9b06812c13c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/graniterapids/floating-point.json`
- Purpose: Granite Rapids floating-point/core arithmetic PMU catalog covering divider utilization, assists, dispatch-port pressure, retired FP arithmetic instruction classes, and half-precision extensions.
- Important symbols/config: Major families are `ARITH.FPDIV_ACTIVE`, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*`, `FP_ARITH_INST_RETIRED.*`, and `FP_ARITH_INST_RETIRED2.*`. Width/precision breakdown is encoded directly in event names and `UMask`. Several events are documented aliases (`PORT_0`=`V0`, etc.).
- Dependencies/integration: Consumed as core PMU events; no uncore unit field is used. Public descriptions emphasize MXCSR `DAZ`/`FTZ` requirements for many retired-arithmetic counters, which is an important runtime precondition rather than just documentation.
- Risks/study notes: Like the cache file, this mixes aliasing with a large family matrix, so consistency checks matter. The arithmetic-retired events count operations differently by vector width and sometimes double-count fused or dot-product-style instructions, so study should treat them as workload-model counters, not simple instruction counts.
