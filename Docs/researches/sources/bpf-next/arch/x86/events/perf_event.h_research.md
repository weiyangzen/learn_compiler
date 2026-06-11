# Research: sources/bpf-next/arch/x86/events/perf_event.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/perf_event.h`
- Purpose: central x86 perf PMU header defining event flags, constraints, per-CPU/per-core runtime state, hybrid PMU abstractions, PEBS/LBR data structures, and the external API used by Intel/AMD/Zhaoxin backends.
- Important symbols/config: `event_constraint`, `extra_reg`, `cpu_hw_events`, `x86_pmu`, `x86_hybrid_pmu`, `perf_capabilities`, PEBS/LBR enums and masks, `PMU_FL_*` feature flags, `hybrid()` access macros, and many `INTEL_*_CONSTRAINT`/`EVENT_*` construction macros. `constraint_match()` assumes “simple” event codes; header explicitly warns it does not handle extended AMD event encodings.
- Dependencies/integration: pulls in generic perf (`linux/perf_event.h`), x86 MSR/FPU/DebugStore headers, and includes `perf_event_flags.h` twice to build the enum and assert arch-flag layout. Backend `.c` files populate `x86_pmu`, event tables, sysfs attrs, and static calls declared here.
- Risks/study notes: this file encodes major scheduler/resource-sharing rules in macros and flags, so misuse is easy. Watch hybrid PMU indirection, extra shared MSRs, exclusive-counter handling, PEBS/PT mode flags, and counter-pair semantics. Good entry points for study are `cpu_hw_events`, `x86_pmu`, `x86_hybrid_pmu`, and the inline enable/disable helpers.
