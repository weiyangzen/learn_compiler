# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/other.json

Source group: `group-004534-c4f6c9caadac`
Grouped report: `Docs/researches/groups/group-004534-c4f6c9caadac_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/westmereex/other.json`
- Purpose: miscellaneous PMU catalog for segment rename behavior, load-dispatch quirks, store-buffer drain, snoop queue activity, and super-queue stalls.
- Important symbols/config: `LOAD_BLOCK.OVERLAP_STORE`, `LOAD_DISPATCH.*`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN.ANY`, `SNOOPQ_REQUESTS*`, `SNOOP_RESPONSE.*`, and `SQ_FULL_STALL_CYCLES`. Outstanding snoop-queue events on counter `0` use paired count and `_NOT_EMPTY` cycle forms via `CounterMask: "1"`.
- Dependencies/integration role: fills gaps not covered by cache/pipeline/floating-point categories, especially coherence traffic and memory-ordering side effects visible at the core PMU level.
- Risks: several events are microarchitecturally specific and easy to overinterpret without pairing them with cache/offcore counters. Counter-0-only outstanding metrics can conflict with other occupancy-style events.
- Study notes: this is a good file for investigating overlap/aliasing pathologies and coherence pressure, especially when offcore metrics suggest remote traffic.
