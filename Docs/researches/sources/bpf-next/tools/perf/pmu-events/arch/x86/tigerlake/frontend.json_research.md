# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/frontend.json

Source group: `group-004531-94cfb787ba54`
Grouped report: `Docs/researches/groups/group-004531-94cfb787ba54_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/tigerlake/frontend.json`
- Purpose: Tiger Lake frontend/fetch/decode event table for resteers, DSB/MITE/MS path selection, frontend-retired stall attribution, i-cache/iTLB misses, and IDQ delivery shortfall.
- Important symbols/config: Important families are `BACLEARS.ANY`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. `FRONTEND_RETIRED.*` entries are configured through `MSRIndex: 0x3F7` plus event-specific `MSRValue`, showing a filtered precise-event design.
- Dependencies/integration: Depends on programmable MSR filters, core PMU counters, and the broader topdown model; pairs naturally with `pipeline.json` recovery/slots events and `virtual-memory.json` ITLB/STLB miss events.
- Risks/study notes: Many counters are thresholded variants of the same base event, so naming differences reflect filter programming more than distinct hardware blocks. Aliases (`DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_*` alias pairs) can produce duplicate semantics if both are surfaced.
