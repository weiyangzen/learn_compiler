# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/cycle_accounting.json

Source group: `group-004450-f117fa72ce9f`
Grouped report: `Docs/researches/groups/group-004450-f117fa72ce9f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/fujitsu/monaka/cycle_accounting.json`
Defines Monaka cycle-accounting raw events around backend wait causes and commit width: `LD_COMP_WAIT*`, `EU_COMP_WAIT`, `FL_COMP_WAIT`, `BR_COMP_WAIT`, `ROB_EMPTY*`, `WFE_WFI_CYCLE`, `RETENTION_CYCLE`, `_0INST_COMMIT`..`_5INST_COMMIT`, `UOP_ONLY_COMMIT`, and L2-miss-specific wait variants. It is raw-code only and pairs naturally with `stall.json`, `gcycle.json`, and `pipeline.json` to explain where cycles go. Risks: counters are heterogeneous and not obviously mutually exclusive, and several descriptions extend the memory hierarchy to L3, which is a semantic change from A64FX.
