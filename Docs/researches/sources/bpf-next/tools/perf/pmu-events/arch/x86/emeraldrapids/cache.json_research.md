# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/cache.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/cache.json`
- Purpose: cache/offcore/memory-access PMU catalog for Emerald Rapids, much broader than the Elkhart Lake subset and reflecting server-class topology and remote-cache/remote-socket distinctions.
- Important symbols/configuration: includes snoop response events (`CORE_SNOOP_RESPONSE.*`), L1/L2 request/line events, `LONGEST_LAT_CACHE.*`, retired memory instruction/uop/load-source events, offcore-response families using `EventCode: "0x2A,0x2B"` with `MSRIndex`/`MSRValue`, `OFFCORE_REQUESTS*`, bus-lock-related `SQ_MISC.BUS_LOCK`, and software prefetch counters.
- Dependencies/integration: depends on a richer PMU schema with 8 generic core counters visible in the matching `counter.json`. Offcore events incorporate remote, SNC, and snoop-forward distinctions that imply tighter coupling to server uncore/coherence behavior.
- Risks: there are many aliases (`L2_REQUEST.ALL` vs `L2_RQSTS.REFERENCES`, `L2_REQUEST.MISS` vs `L2_RQSTS.MISS`) and semantic near-duplicates across remote/local/SNC variants. The multi-code offcore format (`0x2A,0x2B`) and large `MSRValue` masks are easy failure points for parsers.
- Study notes: compared with Elkhart Lake, this file shifts from compact client-core accounting to detailed locality and coherence-source attribution. The presence of remote-socket and SNC variants is the main architectural difference visible in the data.
