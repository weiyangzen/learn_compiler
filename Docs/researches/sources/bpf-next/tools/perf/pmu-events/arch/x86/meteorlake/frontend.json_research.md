# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/frontend.json

Source group: `group-004509-dd62731429f6`
Grouped report: `Docs/researches/groups/group-004509-dd62731429f6_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/meteorlake/frontend.json`
**Purpose:** Declarative PMU event table for Meteor Lake front-end behavior in `perf`, covering both `cpu_core` and `cpu_atom` units. It encodes fetch, decode, branch-resteer, icache, IDQ, DSB/MITE, and frontend-retirement attribution events.

**Important symbols/configuration:** Each object is an event descriptor keyed by `EventName`, `EventCode`, `UMask`, `Counter`, and `Unit`; optional knobs such as `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue` refine programming. The dense families here are `BACLEARS.*`, `DECODE.*`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE*`, `IDQ.*`, `IDQ_BUBBLES.*`, `IDQ_UOPS_NOT_DELIVERED.*`, and `MS_DECODED.*`. `FRONTEND_RETIRED.*` on `cpu_core` is notable because many entries reuse `EventCode 0xc6`/`UMask 0x3` and differentiate semantics via `MSRIndex 0x3F7` + distinct `MSRValue`s; the `LATENCY_GE_*` variants encode thresholds in that MSR value. Some names are explicit aliases (`IDQ_BUBBLES.CYCLES_0_UOPS_DELIV.CORE` vs `IDQ_UOPS_NOT_DELIVERED.CYCLES_0_UOPS_DELIV.CORE`).

**Dependencies/integration role:** This file is data, not logic; `perf`’s PMU-events machinery will parse it and program hardware counters from these fields. It also serves as the source vocabulary for higher-level topdown/frontend metrics, so exact `EventName`/`Unit` strings matter for downstream metric formulas and user-facing event selection.

**Risks:** Several `EventName`s exist in both `cpu_core` and `cpu_atom` namespaces with different encodings and sometimes different semantics (`BACLEARS.ANY`, `FRONTEND_RETIRED.ITLB_MISS`, `MACHINE_CLEARS` in the sibling file). Consumers must key by `Unit`, not name alone. Alias pairs can double-count conceptually if tooling treats them as independent. Sparse or missing `PublicDescription` fields mean operational meaning sometimes lives only in naming. Thresholded and MSR-filtered events are especially fragile because the visible event code is insufficient without the matching MSR payload.

**Study notes:** Read this as a schema-driven catalog of front-end observability: `IDQ*` describes delivery bandwidth, `ICACHE*`/`ITLB` cover fetch latency, `BACLEARS` and `UNKNOWN_BRANCH` capture resteers, and `FRONTEND_RETIRED.*` shifts from cycle counting to retired-instruction attribution.
