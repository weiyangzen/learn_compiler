# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/counter.json

Source group: `group-004470-8a529cd73520`
Grouped report: `Docs/researches/groups/group-004470-8a529cd73520_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/broadwellx/counter.json`
Purpose: Inventory of available fixed and generic counters per PMU unit for BroadwellX.

Important symbols/configuration:
- Core PMU: `CountersNumFixed: 3`, `CountersNumGeneric: 4`.
- Uncore units listed include `CBOX`, `HA`, `IRP`, `PCU`, `QPI`, `R2PCIe`, `R3QPI`, `SBOX`, `UBOX`, `iMC`, each with per-unit generic/fixed counts.

Dependencies:
- Higher-level event scheduling and multiplexing must respect these counts.
- Metrics mixing core and uncore events implicitly depend on this hardware budget.

Integration role:
- Hardware capability description used by `perf` event scheduling/planning for BroadwellX.
- Explains why some metric sets require multiplexing or cannot be grouped together.

Risks:
- Broad metric formulas in `bdx-metrics.json` can exceed available counters, especially when combining core, offcore, and uncore sources.
- Uncore units have heterogeneous capacities; assuming “4 everywhere” would be wrong.

Study notes:
- This file is small but operationally important: it explains collection pressure and why `tma_info_system_mux` exists as a metric.
