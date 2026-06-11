# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/other.json

Source group: `group-004517-2f77bd2e931c`
Grouped report: `Docs/researches/groups/group-004517-2f77bd2e931c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/sapphirerapids/other.json`
- Purpose: small grab-bag of events not fitting the major category files, including page-fault assists, hardware interrupts, streaming-store response classification, and uncore request queue fullness.
- Important symbols/config: `ASSISTS.PAGE_FAULT`, `HW_INTERRUPTS.*`, `OCR.STREAMING_WR.ANY_RESPONSE`, `XQ.FULL_CYCLES`; the streaming-store OCR event uses offcore response MSR filters.
- Dependencies/integration: these events complement `pipeline.json` and `memory.json` by surfacing exceptional conditions and queue backpressure rather than steady-state throughput.
- Risks: category placement is loose; `OCR.STREAMING_WR.*` is related to the larger OCR families elsewhere, so users may miss it if they only inspect `memory.json`; `XQ.FULL_CYCLES` is cycle-based and easy to compare incorrectly with request-count events.
- Study notes: treat this file as “miscellaneous diagnostics”; it is small but useful for explaining pathological runs dominated by interrupts, page faults, or uncore saturation.
