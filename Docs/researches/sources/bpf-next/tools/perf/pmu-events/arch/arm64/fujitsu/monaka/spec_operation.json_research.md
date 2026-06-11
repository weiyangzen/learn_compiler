# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/spec_operation.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/spec_operation.json`
This file is Monaka’s non-FP speculative/operation taxonomy: standard `ArchStdEvent` classes for branches, memory ops, barriers, integer ops, crypto, PC writes, and scalable/fixed integer op counts, plus raw custom events like `PRD_SPEC`, `IEL_SPEC`, `IREG_SPEC`, `BC_LD_SPEC`, `DCZVA_SPEC`, `EFFECTIVE_INST_SPEC`, index-mode counters, and `UOP_SPLIT`. It is central for operation-mix analysis and complements `sve.json` and `fp_operation.json`. Risk: many descriptions say “architecturally executed” even under `*_SPEC`, so readers need to rely on ARM PMU naming rules rather than plain English alone.
