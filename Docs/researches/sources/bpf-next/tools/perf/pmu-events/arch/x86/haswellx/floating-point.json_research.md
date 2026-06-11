# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/floating-point.json

Source group: `group-004489-9d1fc6c87bd1`
Grouped report: `Docs/researches/groups/group-004489-9d1fc6c87bd1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/floating-point.json`
Defines Haswell-EP/EX floating-point and SIMD-assist events. The file is compact but targeted: AVX instruction counting, FP assist categories, SIMD move elimination, and AVX/SSE transition assists.

Important symbols are `AVX_INSTS.ALL`, `FP_ASSIST.*`, `MOVE_ELIMINATION.SIMD_*`, and `OTHER_ASSISTS.AVX_TO_SSE` / `OTHER_ASSISTS.SSE_TO_AVX`. These are useful for explaining heavy-operation and assist-driven slowdowns not visible from generic integer pipeline counters alone.

Dependencies are indirect: [hsw-metrics.json](/home/sansha/Github/learn_compiler/sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json) references `OTHER_ASSISTS.ANY_WB_ASSIST` from the core pipeline file, but these floating-point-specific assists would support adjacent tooling or manual drill-down.

Risks are approximation and model behavior. `AVX_INSTS.ALL` explicitly warns it is approximate and may count non-AVX instructions that use 256-bit machinery. Study notes: this file is best used to explain vector-transition penalties or denormal/assist-heavy workloads after top-down analysis points at microcode/heavy operations.
