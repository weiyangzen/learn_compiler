# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/floating-point.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/floating-point.json`
Defines Arrow Lake floating-point and vector arithmetic PMU events across `cpu_atom`, `cpu_core`, and `cpu_lowpower`. It mixes execution-resource events, retired-op counting, assists, and divider activity.

Key configuration fields are standard PMU selectors plus deprecation metadata. Core-side event families include `FP_ARITH_DISPATCHED.*`, `FP_ARITH_OPS_RETIRED.*`, deprecated `FP_ARITH_INST_RETIRED.*`, and `ASSISTS.*`; atom/lowpower add `FP_FLOPS_RETIRED.*`, `FP_INST_RETIRED.*`, `FP_VINT_UOPS_EXECUTED.*`, `ARITH.FPDIV_*`, `MACHINE_CLEARS.FP_ASSIST`, and `UOPS_RETIRED.FPDIV`. Several descriptions explicitly require MXCSR `DAZ`/`FTZ` for valid retired-op accounting.

Integration role: this feeds perf’s symbolic event database for FP throughput, divider pressure, vector-port utilization, and FP assist diagnosis. The file also exposes architectural differences: `cpu_core` emphasizes operation-weighted retirement and dispatch-port visibility, while atom/lowpower emphasize instruction and uop retirement plus coarse FLOP classes.

Risks: multiple aliases and deprecated names must remain stable for old perf scripts; event names reused across units do not mean equal semantics or equal `EventCode`; some descriptions are inconsistent or sparse, especially lowpower aliases. Study notes: separate “what retired” (`FP_*RETIRED*`) from “where it executed” (`FP_ARITH_DISPATCHED`, `FP_VINT_UOPS_EXECUTED`) and “why it was expensive” (`ARITH.FPDIV_*`, `ASSISTS.*`, `MACHINE_CLEARS.FP_ASSIST`).
