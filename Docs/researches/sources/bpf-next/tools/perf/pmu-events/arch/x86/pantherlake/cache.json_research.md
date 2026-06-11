# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/cache.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/cache.json`
Purpose: Panther Lake cache and broader memory-hierarchy PMU catalog for `perf`, covering L1/L2/LLC behavior, offcore requests, load/store retirement, software prefetch, lock/bus-lock activity, and some latency-threshold sampling events.

Important symbols/configuration: each record is an event descriptor keyed by `EventName`, `EventCode`, `UMask`, `Unit`, and `Counter`. Many entries add `PublicDescription`; some add `CounterMask`, `Data_LA`, `MSRIndex`, `MSRValue`, `EdgeDetect`, or `SampleAfterValue`. The file mixes `cpu_core` and `cpu_atom` encodings under the same logical topic, and sometimes under the same `EventName` with different encodings or semantics, e.g. `L2_REQUEST.ALL`, `LONGEST_LAT_CACHE.*`, `OCR.*`.

Dependencies: depends on the perf PMU-events JSON schema and on Panther Lake PMU unit distinctions. `Counter` assignments should be interpreted against `counter.json`. Offcore-response entries (`OCR.*`) depend on extra MSR programming via `MSRIndex`/`MSRValue`. `Data_LA` and PEBS-style latency events depend on precise sampling support.

Integration role: this is the main cache/memory event namespace that perf will surface for Panther Lake. It encodes both direct architectural events and aliases, letting higher-level tooling map human-readable names to unit-specific raw events.

Risks: heavy aliasing and duplication can confuse consumers. Several names are reused across `cpu_atom` and `cpu_core` with different `EventCode`/`UMask`; selecting the wrong unit would produce invalid measurements. OCR events with `0x2A,0x2B` plus response MSRs are easy to mishandle. Threshold events such as `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_*` and `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` require the matching MSR threshold and often PEBS/PDIST support. Some entries omit `PublicDescription`, so semantics must come from raw fields or vendor docs rather than this file alone.

Study notes: the file is organized more by analysis domain than strict cache level. Useful clusters are `L1D*`, `L2_*`/`L2_RQSTS*`, `LONGEST_LAT_CACHE*`, `MEM_LOAD_*`/`MEM_UOPS_*`, `OCR.*`, `OFFCORE_REQUESTS*`, and `SW_PREFETCH_ACCESS*`. Distinguish occupancy-style events (`*_OUTSTANDING.*`, `L1D_PENDING.*`) from occurrence counters, and note that `SampleAfterValue` is sampling guidance, not event semantics.
