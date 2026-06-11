# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/cache.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/ivybridge/cache.json`
- Purpose: Ivy Bridge cache/offcore event catalog for L1D, L2, LLC, SuperQueue/offcore traffic, memory-load retirement source attribution, and offcore-response MSR-programmed filters.
- Important symbols/config: standard event fields appear alongside `AnyThread`, `PEBS`, `MSRIndex`, and `MSRValue`. The `OFFCORE_RESPONSE.*` family is the most ABI-sensitive part because each logical event requires extra MSR programming, not just `EventCode`/`UMask`.
- Dependencies: strong internal dependency between basic cache events (`L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_*`, `OFFCORE_REQUESTS_*`) and later metric formulas. `OFFCORE_RESPONSE.*` filters also depend on the two-event-code encoding `0xB7, 0xBB` plus MSR selectors.
- Integration role: this is the primary Ivy Bridge memory-hierarchy event source used both for direct perf reporting and as operands in derived topdown metrics.
- Risks: semantic differences between “transactions”, “requests”, “hits”, “misses”, and occupancy/cycle forms are easy to collapse incorrectly. Offcore-response filters are especially fragile because a wrong `MSRValue` changes the meaning entirely while leaving the event name looking valid.
- Study notes: split the file into four blocks when studying: L1/L2 structural events, retired-load data-source PEBS events, offcore request/outstanding events, and offcore-response filtered events. The last block is the most important for understanding how perf maps high-level names to model-specific MSR encodings.
