# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/cache.json

Source group: `group-004458-c0c3f9c18b97`
Grouped report: `Docs/researches/groups/group-004458-c0c3f9c18b97_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlake/cache.json`
- Purpose: declarative Alder Lake cache/memory-hierarchy PMU catalog, covering L1D/L2/LLC behavior, offcore traffic, memory-retired loads/stores, software prefetch, and OCR/offcore response filters.
- Important symbols/configuration: records are keyed by `EventName` plus `Unit`; common fields are `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and optional modifiers like `CounterMask`, `EdgeDetect`, `Invert`, `Deprecated`, `Errata`, `Data_LA`, `MSRIndex`, and `MSRValue`. `cpu_core` and `cpu_atom` frequently define the same logical event name differently.
- Dependencies: depends on the shared pmu-events JSON schema implied by sibling files; OCR events additionally depend on exact offcore filter programming via `MSRIndex`/`MSRValue`, and some latency/load events depend on `Data_LA` precise address support.
- Integration role: this is one of the main event-definition sources for Alder Lake profiling. It mixes architectural-style events (`LONGEST_LAT_CACHE.*`, `MEM_*`) with model-specific offcore/OCR encodings and alias/deprecation glue.
- Risks: `EventName` collisions across `cpu_core` and `cpu_atom` mean consumers must key on `Unit`, not name alone. Deprecated aliases (`L1D_PEND_MISS.L2_STALL`, `OFFCORE_REQUESTS_OUTSTANDING.ALL_DATA_RD`) and duplicate semantics (`L2_REQUEST.*` vs `L2_RQSTS.*`) can skew metric selection. OCR entries with identical names but different `EventCode`/MSR payloads are easy to mishandle. Some descriptions show copy/paste inconsistencies (`XSNP_FWD`/`XSNP_HITM` sharing wording).
- Study notes: the file groups naturally into L1D pending/replacement events, L2 request/evict events, retired memory-source attribution, offcore request counts/outstanding cycles, and OCR response-qualified events. `SampleAfterValue` tends to be lower for rarer events and higher for hot-path counters, which hints at intended sampling cadence.
