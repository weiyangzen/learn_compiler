# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/marked.json

Source group: `group-004451-e858edde4d52`
Grouped report: `Docs/researches/groups/group-004451-e858edde4d52_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power10/marked.json`
Defines POWER10 marked-instruction events for random instruction/event sampling, spanning issue/dispatch/decode/finish/complete states, branch, cache/TLB misses, L2 RC progression, LSU/VSU/FXU issue classes, store drain timing, lock instructions, and marked source-attribution PMC selectors. Important patterns are the `PM_MRK_*` namespace, the PMC1-4 source-select events tied to MMCR3 bit ranges, and the many lifecycle counters for a sampled instruction. Dependencies are POWER10 marked-instruction hardware support, MMCR configuration, and the broader data-source taxonomy reused here. Integration role is sampled-path introspection rather than aggregate counting. Risks are substantial: descriptions make clear that a single store or cancelled instruction may appear multiple times at issue, and marked data-source counts inherit the same demand-vs-prefetch caveats as unmarked versions. Study note: this file is central if studying POWER10 sampling, because it exposes both event occurrence and stage timing.
