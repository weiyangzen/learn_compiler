# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/memory.json

Source group: `group-004490-81e953d24213`
Grouped report: `Docs/researches/groups/group-004490-81e953d24213_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswellx/memory.json`
- Purpose: raw memory, offcore-response, transactional-memory, split-access, and latency-threshold event definitions for Haswell-X.
- Important symbols/config: standard PMU fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`; specialized fields include `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, `Errata`, and latency-threshold programming via `MSRIndex: 0x3F6`.
- Dependencies: offcore events depend on model-specific MSR filter encodings (`0x1a6,0x1a7` plus large `MSRValue` masks); load-latency events require counter `3`, PEBS/data address capture, and threshold MSR programming; many `OFFCORE_RESPONSE.*` names are referenced directly by formulas in `hsx-metrics.json`.
- Integration role: this file supplies the low-level event vocabulary for memory-bandwidth, NUMA, false-sharing, lock-contention, and transactional-abort metrics.
- Risks: heavy use of errata-tagged events (`HSD*`, `HSM*`) means accuracy caveats are explicit; offcore-response masks are opaque and easy to misuse; several events are counter-restricted or PEBS-only; HLE/RTM events are highly feature-dependent and may be unavailable or misleading on systems with TSX disabled.
- Study notes: the file falls into clear clusters: `HLE_RETIRED.*`/`RTM_RETIRED.*`, `TX_*` abort causes, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, misalignment events, and a dense `OFFCORE_RESPONSE.*` matrix split by request type and response source.
