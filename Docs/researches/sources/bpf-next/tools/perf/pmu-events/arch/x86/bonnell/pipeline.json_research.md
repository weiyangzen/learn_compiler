# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/pipeline.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/bonnell/pipeline.json`
- Purpose: Bonnell execution-pipeline PMU catalog for branches, clocks, arithmetic ops, reissue, store forwarding, retirement, and machine clears.
- Important symbols/configuration: central families are `BR_*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `DIV/MUL.*`, `REISSUE.*`, `STORE_FORWARDS.*`, and `UOPS_RETIRED.*`. Fixed counters are explicitly used for instructions and clock events; some precise events advertise `PEBS`.
- Dependencies: perf must distinguish fixed-counter events from programmable ones; PEBS support matters for `BR_INST_RETIRED.MISPRED` and `INST_RETIRED.ANY_P`.
- Integration role: main Bonnell source for core execution analysis and basic CPI/branch behavior studies.
- Risks: naming is older and less uniform than Arrow Lake; some pairs such as `UOPS_RETIRED.ANY`, `.STALLED_CYCLES`, and `.STALLS` share the same visible encoding fields in the excerpt, so consumers must rely on perf’s higher-level event semantics rather than assuming unique raw forms here.
- Study notes: this file is the Bonnell analog of Arrow Lake’s `pipeline.json`, but much smaller and less layered. Start with clock, instruction, branch, and reissue families.
