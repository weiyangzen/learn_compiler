# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json

Source group: `group-004507-8b4c81d46e1c`
Grouped report: `Docs/researches/groups/group-004507-8b4c81d46e1c_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json`

Purpose: declarative PMU event table for Lunar Lake frontend behavior, covering branch resteers/BACLEARS, decode and DSB/MITE/MS activity, frontend-retired attribution, icache/ITLB stalls, IDQ bubbles, and microcode-sequencer entry/busy events.

Important symbols/configuration:
- Event identity is encoded by `EventName`, `EventCode`, `UMask`, and often `Unit` (`cpu_atom` vs `cpu_core`).
- Some events need extra programming via `MSRIndex`/`MSRValue` (`FRONTEND_RETIRED.*` precise-distribution style events on `cpu_core`).
- Sampling hints appear in `SampleAfterValue`; some edge/cycle-period semantics are encoded with `CounterMask`, `EdgeDetect`, and `Invert`.
- The file contains same-named events with different implementations by unit, e.g. `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS` exist in both atom/core forms.

Dependencies and integration role:
- Feeds `perf`’s x86 PMU-event database for Lunar Lake frontend counters.
- Supplies base events consumed later by derived metrics in `lnl-metrics.json`, especially `FRONTEND_RETIRED.*`, `ICACHE_*`, `IDQ.*`, `IDQ_BUBBLES.*`, `DECODE.LCP`, and `DSB2MITE_SWITCHES.*`.

Risks:
- Name reuse across `cpu_atom` and `cpu_core` means consumers must honor `Unit`; naive flat-name lookup would be ambiguous.
- Some semantically related names differ between atom/core implementations, so cross-unit comparisons are not apples-to-apples.
- Deprecated alias `IDQ_BUBBLES.CYCLES_0_UOPS_DELIV.CORE` remains present; tooling must prefer the replacement.
- Heavy use of precise retired/frontend attribution and MSR filters increases sensitivity to correct PMU programming.

Study notes:
- The structure splits into two families: direct stall/source counters (`ICACHE_*`, `IDQ.*`, `DECODE.*`) and retired attribution counters (`FRONTEND_RETIRED.*`) used for topdown-style diagnosis.
- `cpu_core` entries lean on PDIST/retired cost-style events; `cpu_atom` entries expose slot-source style topdown subcauses directly.
