# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/exception.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/exception.json`
This is the Neoverse V3 exception-event table, covering taken exceptions, returns, local faults, and trapped/not-locally-taken cases. Key symbols include `EXC_TAKEN`, `EXC_RETURN`, `EXC_DABORT`, and the trap split family like `EXC_TRAP_DABORT`; they rely on common Arm architectural event semantics. It integrates as the architectural control-flow/fault accounting layer for perf, with the main study risk being locality: several events distinguish “taken locally” from traps routed elsewhere, so totals cannot be naively summed into one generic exception rate.
