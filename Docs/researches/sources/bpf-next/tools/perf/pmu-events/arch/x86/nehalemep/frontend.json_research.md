# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/frontend.json

Source group: `group-004511-8a197fe4d08f`
Grouped report: `Docs/researches/groups/group-004511-8a197fe4d08f_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/nehalemep/frontend.json`
Purpose: minimal Nehalem-EP front-end/decode event set.

Important symbols/configuration: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED` expose decoded macro-instruction and fusion characteristics.

Dependencies/integration role: complements broader execution/cache tables with a small decode-side view. All events are regular core counters.

Risks: coverage is sparse; this is not a full front-end stall model. The two macro-instruction events are related but measure different phenomena: total decode volume vs fusion opportunities realized.

Study notes: useful mainly as a decode mix sanity check, not as a complete front-end bottleneck toolkit.
