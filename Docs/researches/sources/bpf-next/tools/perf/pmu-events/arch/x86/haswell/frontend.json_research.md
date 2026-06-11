# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/frontend.json

Source group: `group-004488-e2e8bdb0b80a`
Grouped report: `Docs/researches/groups/group-004488-e2e8bdb0b80a_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/haswell/frontend.json`
- Purpose: Haswell front-end PMU definitions for branch resteers, i-cache behavior, DSB/MITE/MS delivery paths, and front-end under-delivery to the RAT.
- Important schema/symbols: many `IDQ*` events share `EventCode: 0x79` and are differentiated by `UMask`, `CounterMask`, `EdgeDetect`, or `Invert`; several `IDQ_UOPS_NOT_DELIVERED*` events rely on `CounterMask` thresholds.
- Notable content groups: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.*`, `IDQ.MS_*`, and `IDQ_UOPS_NOT_DELIVERED.*`.
- Dependencies/integration role: this JSON is perf metadata for Haswell front-end analysis, turning complex decoder-path encodings into named diagnostics.
- Risks: some names are near-aliases (`ICACHE.IFDATA_STALL` and `ICACHE.IFETCH_STALL` share encoding); errata `HSD135` affects several IDQ-under-delivery metrics; interpreting `IDQ` events requires attention to whether the metric is uops, cycles, switches, or thresholded “cycles with <= N uops delivered”.
- Study notes: read the `IDQ` family as a matrix over source path (`DSB`, `MITE`, `MS`) and measurement style (uops, cycles, occurrences); the front-end starvation metrics are defined by counter modifiers as much as by the base event code.
