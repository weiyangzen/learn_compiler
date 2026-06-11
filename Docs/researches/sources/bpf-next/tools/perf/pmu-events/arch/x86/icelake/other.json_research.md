# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/other.json

Source group: `group-004493-66af7ff00741`
Grouped report: `Docs/researches/groups/group-004493-66af7ff00741_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelake/other.json`
- Purpose: small supplemental event file for Ice Lake power-license counters and two offcore “any response” classifiers not grouped elsewhere.
- Important symbols: `CORE_POWER.LVL{0,1,2}_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`.
- Dependencies: `icl-metrics.json` uses the `CORE_POWER.*` events for license-level utilization metrics and `OCR.STREAMING_WR.ANY_RESPONSE` in `tma_streaming_stores`.
- Integration role: fills gaps left by the major category files, especially AVX-related turbo-license accounting and response-class totals needed as denominators or generic request counts.
- Risks: the turbo-license counters reflect power-delivery state, not frequency directly; OCR events again depend on offcore filter MSRs and should not be treated like ordinary single-register PMU events.
- Study notes: this file pairs naturally with `memory.json`: `memory.json` gives filtered DRAM/L3-miss variants, while `other.json` contributes the broader “any response” totals.
