# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/other.json

Source group: `group-004513-f1a39d0869e1`
Grouped report: `Docs/researches/groups/group-004513-f1a39d0869e1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/pantherlake/other.json`
Purpose: small catch-all PMU catalog for assists, streaming-store offcore responses, branch-target clears on atom, and uncore queue saturation.

Important symbols/configuration: includes `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `OCR.STREAMING_WR.ANY_RESPONSE` with offcore-response MSRs, `PREDICTION.BTCLEAR` on `cpu_atom`, and `XQ.FULL` on `cpu_core` with `CounterMask=1`.

Dependencies: same schema and unit model as the other Panther Lake files. `OCR.STREAMING_WR.ANY_RESPONSE` depends on `MSRIndex`/`MSRValue` programming. `XQ.FULL` conceptually connects to memory/offcore pressure events from the cache and memory files.

Integration role: provides events that do not fit cleanly into cache, frontend, FP, or memory taxonomies but still matter for perf diagnostics.

Risks: being a residual bucket, the file mixes unrelated mechanisms, so event names alone do not imply a coherent analysis domain. `ASSISTS.PAGE_FAULT` lacks `PublicDescription`, and `PREDICTION.BTCLEAR` is atom-only. `XQ.FULL` is easy to overinterpret because it signals uncore request backpressure but not root cause.

Study notes: the strongest cross-file linkage is `OCR.STREAMING_WR.ANY_RESPONSE` with the other `OCR.*` families, and `XQ.FULL` with broader offcore/memory-pressure analysis. Treat `ASSISTS.*` as exception/assist diagnostics rather than throughput counters.
