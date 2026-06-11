# Research: sources/bpf-next/tools/perf/arch/x86/util/auxtrace.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/util/auxtrace.c`
- Purpose: x86-specific AUX trace backend selection for perf recording.
- Important symbols: `auxtrace_record__init_intel()` scans an `evlist` for events using Intel PT or Intel BTS PMU types and selects the corresponding recorder init function. `auxtrace_record__init()` gates this by CPU vendor string.
- Core logic: detects PMU presence via `perf_pmus__find(INTEL_PT_PMU_NAME/INTEL_BTS_PMU_NAME)`, walks the event list, rejects simultaneous PT+BTS use, and dispatches to `intel_pt_recording_init()` or `intel_bts_recording_init()`.
- Dependencies: perf PMU registry, event list iteration, CPUID string helpers from `header.c`, and Intel-specific auxtrace recording modules.
- Integration role: centralizes architecture/vendor-specific auxtrace initialization so generic perf code can ask for an auxtrace recorder without hardcoding Intel selection logic.
- Risks: only `GenuineIntel,` is recognized here; non-Intel x86 vendors return no auxtrace backend. Mixed PT/BTS configurations are rejected early, which is correct but user-visible.
- Study notes: the vendor gate is string-prefix based, using the formatted CPUID buffer from `get_cpuid()`. This file is policy/glue, not decoder logic.
