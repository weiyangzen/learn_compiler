# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/cache.json

Source group: `group-004484-f4270c51b459`
Grouped report: `Docs/researches/groups/group-004484-f4270c51b459_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/goldmontplus/cache.json`
Defines Goldmont Plus cache/memory hierarchy events, from L1/L2 hit/miss retire events and `LONGEST_LAT_CACHE.*` to a very large `OFFCORE_RESPONSE` matrix keyed by `MSRIndex`/`MSRValue`. Dependencies are explicit on PEBS/Data LA for retired loads and on offcore MSR programming for `0xB7` events; biggest risks are configuration complexity, the many near-duplicate request/response variants, and the fact that `OUTSTANDING` subsets are only exposed on one MSR index in several cases.
