# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/other.json

Source group: `group-004526-2dcf61098a31`
Grouped report: `Docs/researches/groups/group-004526-2dcf61098a31_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/skylakex/other.json`
Purpose: small catch-all PMU table for Skylake-X power-license, interrupt, and memory-disambiguation reset events that do not fit the larger front-end/memory/pipeline buckets.

- Important symbols/configuration:
  - `CORE_POWER.LVL0_TURBO_LICENSE`, `.LVL1_TURBO_LICENSE`, `.LVL2_TURBO_LICENSE`, and `.THROTTLE` all share `EventCode 0x28` with different `UMask` values to describe AVX-related turbo license levels and throttling.
  - `HW_INTERRUPTS.RECEIVED` is a simple interrupt-count event on `EventCode 0xCB`.
  - `MEMORY_DISAMBIGUATION.HISTORY_RESET` is a single event on `EventCode 0x09`.
- Dependencies:
  - Depends on Skylake-X PMU support for the power-license event semantics; names imply tight coupling to AVX turbo behavior.
- Integration role:
  - Provides supplementary observability for power/frequency clipping and external interrupt activity that can explain performance anomalies not attributable to front-end or back-end structure stalls.
- Risks:
  - Very small file, but event interpretation risk is high: “turbo license” counters indicate power-delivery class residency, not instruction counts.
  - Lack of surrounding context in this file means consumers must avoid overinterpreting these as direct workload mix metrics.
- Study notes:
  - This is the repository’s miscellaneous bucket for this model.
  - The `CORE_POWER.*` family is especially relevant when correlating AVX-512-heavy code with frequency behavior.
