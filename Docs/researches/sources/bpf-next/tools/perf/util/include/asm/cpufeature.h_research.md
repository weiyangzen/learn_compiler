# Research: sources/bpf-next/tools/perf/util/include/asm/cpufeature.h

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/include/asm/cpufeature.h`
- Purpose: minimal x86 feature stub for tools/perf assembly reuse.
- Important symbols: `X86_FEATURE_REP_GOOD` defined as `0`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: explicitly documented as enabling inclusion of `arch/x86/lib/memcpy_64.S`.
- Risks: only one feature bit exists here; any new assembly dependency on richer `cpufeature.h` semantics will break or silently miscompile.
- Study notes: this is compatibility scaffolding, not actual CPU feature detection.
