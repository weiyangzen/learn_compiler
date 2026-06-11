# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/sbsa.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/sbsa.json`
Defines four SBSA topdown-style metrics as `MetricExpr` formulas: `frontend_bound`, `bad_speculation`, `retiring`, and `backend_bound`. Important symbols are the reliance on `stall_slot_frontend`, `stall_slot_backend`, `stall_slot`, `op_retired`, `op_spec`, `cpu_cycles`, and the special `#slots` placeholder; all metrics are grouped into `Default;TopdownL1`. Dependencies are the existence of slot-based stall events and operation retire/speculate events in the underlying PMU database. Integration role is not event definition but metric composition for perf stat/report. Risks are silent nonsense if the platform does not expose matching slot semantics, plus divide-by-zero or misleading values when `op_spec` is tiny. Study note: this file is the clearest statement that the T410 arm64 data is intended to support topdown analysis, not only raw counting.
