# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/other.json

Source group: `group-004463-d427dd83c955`
Grouped report: `Docs/researches/groups/group-004463-d427dd83c955_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/arrowlake/other.json`
Holds miscellaneous Arrow Lake PMU events that do not fit cleanly into cache/frontend/floating-point buckets: assists, bus locks, dynamic prefetch throttling, streaming-store OCR filters, XQ fullness/promotion, and a deprecated LBR alias.

Important symbols/configuration include `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT`; `BUS_LOCK.*` for atom; `DYNAMIC_PREFETCH_THROTTLER.LEVEL*`; streaming-write offcore response filters (`OCR.*STREAMING_WR.*`) using `MSRIndex 0x1a6,0x1a7`; `XQ.FULL`; and atom-only `XQ_PROMOTION.*`. The deprecated `LBR_INSERTS.ANY` aliases `MISC_RETIRED.LBR_INSERTS`, so name compatibility matters even though the canonical event is elsewhere.

Integration role: this is the catch-all event catalog that still matters for perf users diagnosing locks, prefetch-throttling policy, streaming stores, and external-queue behavior. It complements the more domain-focused JSON files by exposing hardware features that cross subsystem boundaries.

Risks: because this file mixes unrelated mechanisms, semantic consistency is weak and unit coverage is uneven; some events exist only for `cpu_atom`, some only for `cpu_core`, and identical OCR names can appear here and in other files with different counter domains. Study notes: separate three classes when reading it: exception/assist signals, queue/lock contention, and MSR-filtered offcore streaming-store events.
