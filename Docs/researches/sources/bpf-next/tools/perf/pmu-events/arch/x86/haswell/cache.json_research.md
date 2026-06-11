# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/cache.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/cache.json`
- Purpose: Haswell core cache/memory PMU catalog covering L1D, L2, LLC/long-latency cache, retired memory uops, offcore requests/outstanding requests, and offcore-response MSR-programmed filters.
- Important schema/symbols: besides normal `EventCode`/`UMask`, this file uses `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, and for offcore response events `MSRIndex` plus `MSRValue`; `OFFCORE_RESPONSE` uses the special event-select pair `0xB7, 0xBB`.
- Notable content groups: `L1D_PEND_MISS*`, `L2_RQSTS*`, `L2_TRANS*`, `LONGEST_LAT_CACHE*`, `MEM_LOAD_UOPS_*`, `MEM_UOPS_RETIRED*`, `OFFCORE_REQUESTS*`, `OFFCORE_REQUESTS_OUTSTANDING*`, and many canned `OFFCORE_RESPONSE.*` filters for LLC-hit/snoop outcomes.
- Dependencies/integration role: this is a perf event definition file for Haswell core PMUs; it provides both straightforward architectural aliases and higher-level prebuilt offcore-response encodings that require auxiliary MSR programming.
- Risks: several events carry errata tags, so published semantics are qualified; many event families share encodings and differ only by masks or counter modifiers; offcore-response events are ABI-sensitive because the symbolic name implies a paired MSR filter value, not just an event code.
- Study notes: distinguish simple counts from occupancy-style metrics (`CounterMask`-based cycles or outstanding depth); PEBS/Data_LA markers matter for sampling workflows; the canned `OFFCORE_RESPONSE.*` entries are effectively precomposed filter recipes and should be treated differently from ordinary core events.
