# Research: sources/bpf-next/arch/x86/events/intel/uncore.h

Source group: `group-000910-78a280bc8ebc`
Grouped report: `Docs/researches/groups/group-000910-78a280bc8ebc_research.md`

## `sources/bpf-next/arch/x86/events/intel/uncore.h`
- Purpose: primary public header for Intel uncore PMU support, defining object model, access helpers, event encoding, and platform hooks.
- Important symbols/config: `struct intel_uncore_type`, `intel_uncore_ops`, `intel_uncore_pmu`, `intel_uncore_box`, `freerunning_counters`, PCI encoding macros, `UNCORE_PMC_IDX_*`, discovery domain/platform init structs, and many inline helpers for MSR/PCI/MMIO address calculation.
- Dependencies: perf core, PCI, APIC/topology, and platform-specific source files that fill `intel_uncore_type` instances and exported globals.
- Integration role: establishes the contract every platform backend uses. The inline helpers centralize how counter/config register addresses are derived across transport types.
- Risks: many fields in `intel_uncore_type` are overloaded by transport or platform (`msr_offset` vs `mmio_offset`, custom `pmu`, `boxes` as discovery tree), so misuse is easy. Free-running event encoding is non-obvious and partly synthetic.
- Study notes: learn `intel_uncore_type` and `intel_uncore_box` first; most other code is plumbing around them. The `is_freerunning_event()` and `uncore_freerunning_*()` helpers explain how pseudo-events map onto read-only counters.
