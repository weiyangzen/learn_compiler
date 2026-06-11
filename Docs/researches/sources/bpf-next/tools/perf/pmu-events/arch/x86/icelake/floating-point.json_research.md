# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/floating-point.json

Source group: `group-004492-c1d94bd4eda4`
Grouped report: `Docs/researches/groups/group-004492-c1d94bd4eda4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/floating-point.json`
- Purpose: Ice Lake floating-point PMU table focused on retired FP arithmetic width/type breakdowns and FP assist counting.
- Important symbols/config: key events are `ASSISTS.FP` and the `FP_ARITH_INST_RETIRED.*` family spanning scalar, 128/256/512-bit, packed single/double, and aggregate flop-class aliases like `4_FLOPS`, `8_FLOPS`, and `VECTOR`. All use core counters `0-7`.
- Dependencies/integration: standard perf core PMU schema; semantically tied to SIMD width and precision distinctions rather than uncore units.
- Risks: these counters are easy to misuse because descriptions repeatedly note special counting rules for fused operations and `DPP`, and several events require MXCSR `DAZ`/`FTZ` settings for correct interpretation. Aggregate aliases overlap with more specific width/type aliases, so summing them naively would double count.
- Study notes: the file is organized around semantic rollups: exact lane-width/type counters, broader flop buckets (`4_FLOPS`, `8_FLOPS`), and whole-class totals (`SCALAR`, `VECTOR`). Start with `VECTOR`/`SCALAR`, then refine into precision and width only if needed.
