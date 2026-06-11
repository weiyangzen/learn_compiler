# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/other.json

Source group: `group-004480-196f2ee71e47`
Grouped report: `Docs/researches/groups/group-004480-196f2ee71e47_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/other.json`
- Purpose: JSON array of miscellaneous Emerald Rapids PMU event definitions that do not fit the larger thematic files. Each object describes a perf event encoding plus human-facing text and sampling defaults.
- Important symbols/configuration: core fields are `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Some events add `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue`, which means raw encoding sometimes requires extra qualifier bits or model-specific register programming. Notable entries include `ASSISTS.PAGE_FAULT`, `HW_INTERRUPTS.*`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL_CYCLES`.
- Dependencies: depends on perf’s PMU event parser understanding Intel-style event fields and on hardware support for the listed general counters or PDIST behavior. `OCR.STREAMING_WR.ANY_RESPONSE` also depends on offcore-response MSRs (`0x1a6,0x1a7`), so it is not just a simple `event/umask` pair.
- Integration role: extends Emerald Rapids coverage with assist, interrupt, offcore-response, and queue/fullness signals that can be selected directly by users or referenced indirectly by derived metrics.
- Risks: offcore/MSR-backed events are fragile because incorrect MSR programming or counter selection changes semantics. Counter availability is constrained (`0,1,2,3` versus `0-7`), so derived tooling must respect placement limits. Sparse descriptions on some entries mean users may rely on event names alone.
- Study notes: read this file as a set of low-level encodings. Events here are especially relevant when investigating OS/interrupt overhead, page-fault assists, offcore store responses, or uncore request saturation.
