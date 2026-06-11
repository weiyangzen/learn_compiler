# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/counter.json

Source group: `group-004494-d11a769155bf`
Grouped report: `Docs/researches/groups/group-004494-d11a769155bf_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/counter.json`
Purpose: describes counter inventory per PMU unit for Ice Lake Xeon, giving perf the hardware capacity metadata needed for scheduling and validation.

Important symbols/configuration:
- Each object names a `Unit` and declares `CountersNumFixed` and `CountersNumGeneric`.
- Visible units include `core`, `CHA`, `IIO`, `IRP`, `iMC`, `M2M`, `UPI`, `M2PCIe`, `M3UPI`, `PCU`, `UBOX`.
- `core` exposes `4` fixed and `8` generic counters; uncore units are mostly generic-only, except `iMC` and `UBOX` each show one fixed counter.

Dependencies:
- Consumed by perf’s PMU-events metadata path rather than by runtime counting logic directly.
- Tied to uncore PMU naming conventions exposed by kernel/perf for these units.

Integration role:
- Complements event-definition JSONs by telling tooling how many counters can be scheduled per unit.
- Especially relevant for uncore collection where unit namespaces differ from core PMU events.

Risks:
- Type consistency is imperfect: most numeric values are strings, but `UBOX.CountersNumFixed` is an unquoted number `1`. A tolerant JSON consumer is fine, but schema code expecting uniform string types may break.
- This file gives counts only, not constraints such as shared boxes, instance counts, or pairing rules.

Study notes:
- Treat this as capacity metadata, not an event list.
- It is the quickest place to see that `icelakex` differs from client parts by exposing many uncore PMU domains.
