# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/instruction.json

Source group: `group-004447-e2698ea26466`
Grouped report: `Docs/researches/groups/group-004447-e2698ea26466_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/ampere/ampereonex/instruction.json`
Instruction table for AmpereOneX mixes architectural retirement/speculation events with implementation-defined refinements: `ASE_SCALAR_SPEC`, `ASE_VECTOR_SPEC`, `CSDB_SPEC`, and several `ICF_PREFETCH_*` drop/dispatched counters. These new symbols enable vector/scalar mix and prefetch-efficiency analysis; study note: unlike AmpereOne, `OP_SPEC` is present as an architectural alias here.
