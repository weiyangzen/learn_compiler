# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/other.json

Source group: `group-004510-8036d1f8b28c`
Grouped report: `Docs/researches/groups/group-004510-8036d1f8b28c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/other.json`
Purpose: a raw event definition table for Meteor Lake “other” PMU events that do not fit the main architectural groups, including assists, streaming-store offcore response events, a deprecated alias, and an uncore backpressure event.

Important symbols/configuration: entries use raw-event fields such as `EventName`, `EventCode`, `UMask`, `Counter`, and optional `CounterMask`, `MSRIndex`, `MSRValue`, `Deprecated`, `PublicDescription`, and `SampleAfterValue`. Notable events visible here are:
- `ASSISTS.HARDWARE` and `ASSISTS.PAGE_FAULT` on `cpu_core`, both using `EventCode 0xc1` with different `UMask` values.
- `OCR.*STREAMING_WR.ANY_RESPONSE` variants for `cpu_atom` and `cpu_core`, which require offcore-response MSR programming via `MSRIndex 0x1a6,0x1a7` and different `MSRValue` filters.
- `LBR_INSERTS.ANY`, explicitly marked deprecated and aliased in description.
- `XQ.FULL_CYCLES`, a `cpu_core` cycle-style event using `CounterMask: 1`.

Dependencies/integration role: these are foundational raw event specs that derived metrics can reference by name. The OCR events depend on extra MSR filter programming, not just event select/umask, so they are more configuration-sensitive than simple core events. The `Unit` field again splits applicability between `cpu_atom` and `cpu_core`, which matters because one event name (`OCR.STREAMING_WR.ANY_RESPONSE`) is defined separately for both domains with different counter availability.

Risks/study notes: the strongest risk is misprogramming offcore-response events, since `MSRValue` encodes the filter semantics and must match the PMU domain. Counter availability is uneven (`0-7` on atom, `0-3` on core for some events), so scheduling/multiplexing pressure may differ. The deprecated `LBR_INSERTS.ANY` should be treated as compatibility baggage rather than a preferred interface. This file is small enough to study event-by-event; focus on how `EventCode`/`UMask` combine with `MSRIndex`/`MSRValue`, because that is the ABI-relevant part for tooling that emits raw perf encodings.
