# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/floating-point.json

Source group: `group-004494-d11a769155bf`
Grouped report: `Docs/researches/groups/group-004494-d11a769155bf_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/floating-point.json`
Purpose: declarative FP PMU event catalog for Ice Lake Xeon, mostly covering retired floating-point arithmetic width/type breakdowns plus FP assists.

Important symbols/configuration:
- `ASSISTS.FP` (`EventCode 0xc1`, `UMask 0x2`) counts microcode FP assists.
- `FP_ARITH_INST_RETIRED.*` uses one event code (`0xc7`) with many `UMask` slices for scalar/vector, precision, and width-specific accounting.
- All visible events are available on counters `0..7`, indicating broader scheduling flexibility than many cache/TLB events.
- Descriptions explicitly encode flop-equivalence semantics, including special handling where DPP and FMA/FNMA-style instructions count twice.

Dependencies:
- Consumed by perf PMU-events tooling as model-specific aliases.
- Semantics depend on MXCSR state: many descriptions state DAZ/FTZ must be set for reliable usage.

Integration role:
- Provides the floating-point performance vocabulary for this model: scalar vs vector, 128/256/512-bit width, single vs double precision, and aggregate flop buckets like `4_FLOPS`, `8_FLOPS`, `VECTOR`.

Risks:
- These are not simple instruction counters; several entries count computational operations per element and double-count some instruction forms. Misreading them as raw retired-instruction counts will distort analysis.
- Requirements around DAZ/FTZ are only documented in descriptions, not encoded structurally, so users/tools must know the caveat externally.
- Aggregate aliases (`SCALAR`, `VECTOR`, `4_FLOPS`, `8_FLOPS`) overlap with narrower aliases and are not additive-safe.

Study notes:
- The file is best read as a taxonomy of FP throughput views rather than mutually exclusive counters.
- Width/precision-specific aliases are useful for vectorization studies; `ASSISTS.FP` is the outlier for exceptional slow-path behavior.
- `VECTOR` (`UMask 0xfc`) is a broad rollup across packed forms.
