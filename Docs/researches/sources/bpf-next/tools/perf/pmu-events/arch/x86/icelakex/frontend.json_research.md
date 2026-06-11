# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/frontend.json

Source group: `group-004494-d11a769155bf`
Grouped report: `Docs/researches/groups/group-004494-d11a769155bf_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/frontend.json`
Purpose: Ice Lake Xeon front-end PMU event table for perf, covering branch resteers, decode path switches, instruction-cache stalls, DSB/MITE/MS delivery, and retire-side attribution of front-end starvation.

Important symbols/configuration:
- Basic frontend pipeline events include `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `ICACHE_*`, `IDQ.*`, `IDQ_UOPS_NOT_DELIVERED.*`.
- `FRONTEND_RETIRED.*` is a special family using `EventCode 0xc6`, `UMask 0x1`, and per-alias `MSRIndex: "0x3F7"` / `MSRValue` filters to select miss class or latency threshold.
- Several aliases are explicitly marked as the same hardware event under alternate names, e.g. `DECODE.LCP` vs `ILD_STALL.LCP`, `ICACHE_DATA.STALLS` vs `ICACHE_16B.IFDATA_STALL`, `ICACHE_TAG.STALLS` vs `ICACHE_64B.IFTAG_STALL`.
- Counter ranges differ: many delivery/stall events use `0..3`, while `FRONTEND_RETIRED.*` and `IDQ_UOPS_NOT_DELIVERED.*` use `0..7`.

Dependencies:
- Parsed by perf PMU event tooling.
- `FRONTEND_RETIRED.*` depends on extra MSR filter programming similar to offcore-response events, but via `MSR 0x3F7`.
- Semantics depend on Intel front-end structures: DSB, MITE, MS, IDQ, RAT-visible bubble slots.

Integration role:
- Supplies both cause-side and effect-side views of front-end problems:
  - cause-side: cache/tag misses, branch resteers, DSB/MITE transitions
  - delivery-side: `IDQ.*` and `IDQ_UOPS_NOT_DELIVERED.*`
  - retire-side attribution: `FRONTEND_RETIRED.*` miss classes and latency-threshold buckets

Risks:
- Alias duplication can confuse downstream consumers if they assume unique encodings imply unique meanings.
- `FRONTEND_RETIRED.LATENCY_GE_*` buckets are thresholded filters, not disjoint histogram bins; larger thresholds are subsets of smaller ones.
- Mixed counter domains and MSR-programmed filters add scheduling complexity.
- Some descriptions rely on nuanced conditions like “not interrupted by a back-end stall,” so they should not be interpreted as pure front-end cycle totals.

Study notes:
- The most informative split is between fetch-source delivery (`IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`) and retire-attributed starvation (`FRONTEND_RETIRED.*`).
- `IDQ_UOPS_NOT_DELIVERED.CORE` is a deficit-style metric, while `CYCLES_FE_WAS_OK` uses `Invert: "1"` to encode the opposite condition.
- The latency-threshold family provides a ready-made way to study severity of front-end starvation without raw post-processing.
