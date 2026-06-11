# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/floating-point.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/floating-point.json`
Purpose: PMU catalog for Panther Lake floating-point execution, retirement, assists, vector-port usage, and FLOP classification.

Important symbols/configuration: key families include `ARITH.*` divider activity/occupancy, `ASSISTS.*`, `FP_ARITH_DISPATCHED.*` per vector port, `FP_ARITH_OPS_RETIRED.*` on `cpu_core`, `FP_FLOPS_RETIRED.*` and `FP_INST_RETIRED.*` on `cpu_atom`, `FP_VINT_UOPS_EXECUTED.*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Width/type distinctions are encoded in names and `UMask` values, while `Unit` separates core and atom PMUs.

Dependencies: depends on the same PMU-events schema and on unit-specific encodings. Several `cpu_core` retired-FP events explicitly mention MXCSR `DAZ`/`FTZ` requirements in `PublicDescription`, so measurement correctness depends on software FP mode, not just counter programming.

Integration role: supplies perf with the floating-point namespace needed for throughput, instruction-mix, and divider/assist analysis across Panther Lake’s heterogeneous core types.

Risks: `cpu_core` and `cpu_atom` expose different abstractions for FP work, so comparing counts directly across units is unsafe. Naming overlaps such as `ARITH.FPDIV_ACTIVE` hide different raw encodings. FLOP-style events count weighted operations, while instruction-retired events count retired instructions; mixing them can produce misleading “performance” ratios. Some entries are terse placeholders, e.g. `ASSISTS.SSE_AVX_MIX`, `FP_ARITH_OPS_RETIRED.VECTOR_128B`, which weakens self-documentation.

Study notes: separate the file into execution pressure (`FP_ARITH_DISPATCHED.*`, `FP_VINT_UOPS_EXECUTED.*`), activity/latency (`ARITH.*`, `UOPS_RETIRED.FPDIV`), and semantic workload classification (`FP_ARITH_OPS_RETIRED.*`, `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`). The `cpu_core` side emphasizes operation-weighted retirement; the `cpu_atom` side emphasizes instruction class and port usage.
