# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/floating-point.json

Source group: `group-004506-79f88b557c56`
Grouped report: `Docs/researches/groups/group-004506-79f88b557c56_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/floating-point.json`
- Purpose: Lunarlake floating-point PMU catalog for both `cpu_core` and `cpu_atom`, covering divider utilization, FP dispatch/execution, retired FP arithmetic/ops, assists, and mixed SSE/AVX or vector-port pressure.
- Important symbols/config: divider activity is exposed via `ARITH.FPDIV_ACTIVE`, `ARITH.FPDIV_OCCUPANCY`, and `ARITH.FPDIV_UOPS`; arithmetic dispatch via `FP_ARITH_DISPATCHED.V{0..3}`; retired arithmetic via `FP_ARITH_OPS_RETIRED.*` and aliased/deprecated `FP_ARITH_INST_RETIRED.*`; atom-side instruction/operation families include `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `FP_VINT_UOPS_EXECUTED.*`, and `UOPS_RETIRED.FPDIV`. `ASSISTS.FP`, `ASSISTS.SSE_AVX_MIX`, and `MACHINE_CLEARS.FP_ASSIST` cover exceptional/microcode-heavy cases.
- Dependencies: heterogeneous `Unit` values matter again. Some events are count-per-cycle occupancy metrics (`CounterMask: "1"` on divider-active events), others are retired instruction/op counts. The deprecation markers are structured and should drive UI/help text toward `FP_ARITH_OPS_RETIRED.*`.
- Integration role: this file gives perf enough metadata to analyze FP throughput, vector width mix, divider pressure, and microcode-assist pathologies on Lunarlake, split cleanly between core and atom PMUs.
- Risks: there are many aliases and deprecated names around `FP_ARITH_INST_RETIRED.*` versus `FP_ARITH_OPS_RETIRED.*`; tooling should present one canonical family. Descriptions note DAZ/FTZ requirements for several core FP-arithmetic retired events, but that requirement is only textual, not machine-enforced. Identical event names across core/atom again require PMU-unit-aware lookup.
- Study notes: read the file in three layers: execution pressure (`DISPATCHED`, `FPDIV_*`, `FP_VINT_UOPS_EXECUTED`), retired work (`FP_ARITH_OPS_RETIRED`, `FP_FLOPS_RETIRED`, `FP_INST_RETIRED`), and exceptional behavior (`ASSISTS.*`, `MACHINE_CLEARS.FP_ASSIST`). The core tables emphasize semantic FLOP weighting and vector width, while atom tables emphasize instruction class and execution-port usage.
