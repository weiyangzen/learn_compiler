# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/marked.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/marked.json`
Purpose: a Power9 catalog of marked-instruction and marked-load events, plus related translation, cache-source, radix page-walk-cache, and completion-stall counters. This is the main source for latency-style events used by marked sampling metrics.

Important symbols: lifecycle markers (`PM_MRK_INST`, `PM_MRK_INST_DECODED`, `..._DISP`, `..._FIN`, `..._CMPL`), marked load-source counts/latencies (`PM_MRK_DATA_FROM_*`, `..._CYC` in other files), marked translation reloads (`PM_MRK_DPTEG_FROM_*`), and marked branch/store state (`PM_MRK_BR_*`, `PM_MRK_ST*`). Dependencies are especially important with `metrics.json`, where average latency formulas divide marked cycle totals by marked counts.

Integration role: this file underpins latency estimation and source-attributed miss-cost modeling. It complements non-marked source counters from `memory.json`/`pipeline.json` by providing sampled cost, not just frequency.

Risks: some marked latency components live outside this file in `other.json` and `pipeline.json`, so studying only this file gives an incomplete marked-event map. Descriptions repeatedly note Radix-vs-HPT behavior and PDE exclusion, which matters for correct translation interpretation.

Study notes: distinguish marked count events from marked cycle events and from marked lifecycle events. The key conceptual use is “count the source” plus “count cycles for that source,” enabling derived latency metrics.
