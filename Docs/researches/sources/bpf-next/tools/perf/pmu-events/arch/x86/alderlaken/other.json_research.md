# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/other.json

Source group: `group-004459-11661c2d9ed0`
Grouped report: `Docs/researches/groups/group-004459-11661c2d9ed0_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/alderlaken/other.json`
Holds a small miscellaneous set: one deprecated alias and streaming-store OCR filters. Important symbols are deprecated `LBR_INSERTS.ANY` and `OCR.{FULL_STREAMING_WR,PARTIAL_STREAMING_WR,STREAMING_WR}.ANY_RESPONSE` with explicit `MSRIndex`/`MSRValue` filters. It integrates as supplemental event coverage outside the main cache/pipeline buckets. Risks: `LBR_INSERTS.ANY` is deprecated in favor of `MISC_RETIRED.LBR_INSERTS`, and OCR streaming-write filters are easy to misconfigure or compare incorrectly against ordinary store events. Study notes: the split between full and partial 64-byte streaming writes is one of the few places where write granularity is modeled explicitly.
