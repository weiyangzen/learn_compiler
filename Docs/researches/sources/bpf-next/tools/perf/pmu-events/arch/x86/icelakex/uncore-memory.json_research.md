# Research: sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-memory.json

Source group: `group-004497-e324b01994a1`
Grouped report: `Docs/researches/groups/group-004497-e324b01994a1_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/x86/icelakex/uncore-memory.json`
- Purpose: large uncore iMC event catalog for Ice Lake Xeon memory-controller observability, spanning DRAM command traffic, PMM traffic, queue occupancy, power/throttle states, scoreboard behavior, and 2LM tag checks.
- Important symbols/config: repeated schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, plus qualifiers like `Experimental` and `Deprecated`. Units split mainly between `iMC` and `imc_free_running`; one event uses `Counter: "FIXED"` and another `Counter: "4"` for free-running hardware.
- Dependencies: many entries are compositional families sharing a base event code with different `UMask`s, e.g. `UNC_M_CAS_COUNT.*`, `UNC_M_PRE_COUNT.*`, `UNC_M_PMM_*`, `UNC_M_SB_*`, `UNC_M_TAGCHK.*`. Consumers must also honor nonstandard fields like `Deprecated` and experimental aliases.
- Integration role: this is the main source of perf-visible uncore memory events for this microarchitecture; it also exposes package-wide accounting via `PerPkg: "1"` and encodes PMM/2LM-specific telemetry not present in generic core PMU tables.
- Risks: the file carries many deprecated-to-new-name migrations and several naming/description mismatches that can confuse tooling or analysts, especially in `UNC_M_SB_ACCESSES.*`, `UNC_M_SB_CANARY.*`, and starvation families where old and new names coexist. Some descriptions are truncated or generic, so the `EventName`/bit encoding is often more reliable than prose.
- Study notes: read it by subsystems rather than linearly: DRAM command events, PMM queues, scoreboard/tag-check/2LM events, then power/throttle counters. Pay attention to which metrics are occupancy accumulators versus simple occurrence counters.
