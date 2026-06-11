# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/counter.json

Source group: `group-004478-6ffb7901ecdc`
Grouped report: `Docs/researches/groups/group-004478-6ffb7901ecdc_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/emeraldrapids/counter.json`
- Purpose: counter-topology manifest for Emerald Rapids across core and multiple uncore units.
- Important symbols/configuration: `core` exposes `CountersNumFixed: 4` and `CountersNumGeneric: 8`; many uncore units are listed separately, including `PCU`, `IRP`, `M2PCIe`, `IIO`, `iMC`, `M2M`, `M3UPI`, `UPI`, `CHA`, `CXLCM`, `CXLDP`, `MCHBM`, `M2HBM`, `UBOX`, and `MDF`.
- Dependencies/integration: this metadata defines the scheduling envelope for both core PMU JSON files and uncore event sets elsewhere in the architecture tree.
- Risks: mixed-unit inventories mean consumers must bind events to the correct PMU domain; assuming a core-only model would be incorrect for this architecture. Counter counts vary significantly by unit.
- Study notes: the contrast with Elkhart Lake is stark: Emerald Rapids exposes a multi-unit server platform view, not just a single `core` PMU envelope.
