# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-memory.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/uncore-memory.json`
Purpose: Meteor Lake memory-controller and IMC bandwidth/command event definitions, combining free-running counters and standard iMC programmable events.

Important symbols/configuration: free-running units `imc_free_running_0` and `_1` expose `UNC_MC{0,1}_{RDCAS,WRCAS,TOTAL_REQCOUNT}_FREERUN` with fixed `EventCode: 0xff` and slot-specific `Counter` indices. Standard `iMC` events include ACT/CAS/PRE command counts, read/write/total data transfer counts, and thermal state indicators, all `PerPkg: "1"`.

Dependencies/integration role: these entries cover DRAM command traffic and transferred data at the memory-controller layer, complementing core-side miss metrics and uncore interconnect request metrics.

Risks: free-running counters and regular `iMC` events use different units and likely different programming/collection behavior. Data counters increment in 32B chunks, not bytes directly; request totals can exceed realized DRAM bandwidth due to merging, which the descriptions explicitly warn about. Thermal events are marked experimental.

Study notes: distinguish command counts (`ACT`, `CAS`, `PRE`) from transfer volume (`*_DATA`) and from ingress request counts (`TOTAL_REQCOUNT_FREERUN`); they answer different performance questions.
