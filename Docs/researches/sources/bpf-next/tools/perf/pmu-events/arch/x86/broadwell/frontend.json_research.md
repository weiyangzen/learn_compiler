# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/frontend.json

Source group: `group-004465-d798b3b51185`
Grouped report: `Docs/researches/groups/group-004465-d798b3b51185_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwell/frontend.json`
- Purpose: raw frontend/decode-path PMU definitions for Broadwell, covering branch resteers, icache stalls, DSB/MITE/MS delivery behavior, and uop under-delivery to RAT.
- Important symbols/configuration:
  - Branch/frontend disruption: `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.IFDATA_STALL`, `ICACHE.MISSES`.
  - Delivery-path accounting: `IDQ.ALL_DSB_*`, `IDQ.ALL_MITE_*`, `IDQ.DSB_*`, `IDQ.MITE_*`, `IDQ.MS_*`, `IDQ.EMPTY`.
  - Frontend shortfall: `IDQ_UOPS_NOT_DELIVERED.*`, including `CYCLES_0_UOPS_DELIV.CORE`.
  - Several entries refine the same base event with `CounterMask`, `EdgeDetect`, or `Invert`.
- Dependencies/integration:
  - `bdw-metrics.json` uses these events heavily for `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_ms_switches`, `tma_icache_misses`, and branch-resteer metrics.
- Risks:
  - Semantics are subtle: many counters measure cycles, not events, and some measure “not delivered” slots only when RAT/backend conditions hold.
  - The same event code/umask pair can represent distinct derived counters depending on `CounterMask`, `Invert`, or `EdgeDetect`; consumers must preserve those modifiers exactly.
  - DSB/MITE/MS distinctions are path-sensitive and easy to misread if only the `EventName` prefix is considered.
- Study notes: map this file onto the Broadwell frontend pipeline: branch prediction/resteer, icache supply, DSB vs MITE delivery, microcode sequencer involvement, then RAT-facing under-delivery. That ordering lines up with the derived metrics.
