# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/cache.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/cache.json`
Defines Arrow Lake cache/memory-hierarchy PMU events for `perf`, spanning `cpu_atom`, `cpu_core`, and `cpu_lowpower`. It is data, not logic: each object encodes event selector state (`EventCode`, `UMask`, optional `CounterMask`, `MSRIndex`/`MSRValue`, `Data_LA`) plus user-facing naming and descriptions.

Important symbols/configuration are the repeated cache families: `L1D_*`, `L2_*`, `LONGEST_LAT_CACHE.*`, `MEM_*`, `OFFCORE_REQUESTS*`, `OCR.*`, `SW_PREFETCH_ACCESS.*`, and topdown-facing events like `TOPDOWN_FE_BOUND.ICACHE`. Offcore/OCR records are ABI-relevant because they require paired event codes (`0x2A,0x2B`) and response-filter MSRs (`0x1a6,0x1a7`); latency-threshold events use `MSRIndex 0x3F6`; some retired-memory events set `Data_LA=1`, implying load-address/PEBS-style sampling support.

Integration role: this file is a catalog consumed by perf’s x86 PMU event parser so users can request symbolic events instead of raw encodings. The file also bridges heterogeneous Arrow Lake PMUs by reusing event names across units while changing encodings, descriptions, and sometimes semantics.

Main risks are data-quality and semantic drift. There are many aliases and near-duplicates (`L2_REQUEST.ALL` vs `L2_RQSTS.ANY`, repeated names across units, same event names with different `SampleAfterValue`s or descriptions), and some events are only meaningful with PEBS or specific counters. For study, group the file by mechanism: cache fills/evictions, outstanding misses/stalls, retired load/store source attribution, offcore response filters, and topdown/frontend-tagged memory pressure.
