# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-interconnect.json

Source group: `group-004464-1d8a932a7c04`
Grouped report: `Docs/researches/groups/group-004464-1d8a932a7c04_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/uncore-interconnect.json`
- Purpose: Arrow Lake uncore interconnect / arbitration event definitions for `HAC_ARB`.
- Important symbols/configuration: request-tracker and transaction events such as `UNC_HAC_ARB_REQ_TRK_REQUEST.DRD`, `UNC_HAC_ARB_TRANSACTIONS.{ALL,READS,WRITES}`, and `UNC_HAC_ARB_TRK_REQUESTS.ALL`; all are `PerPkg: 1`.
- Dependencies: assumes perf can bind these events to the `HAC_ARB` PMU; transaction classification is encoded entirely in `UMask`.
- Integration role: package-level visibility into coherent interconnect traffic and request allocation.
- Risks: names distinguish “request tracker” vs “transactions,” so mixing them in analysis would produce misleading ratios; writes explicitly exclude `Mflush`.
- Study notes: this file is narrow but important for uncore bandwidth accounting, especially when paired with `uncore-cache.json` and `uncore-memory.json`.
