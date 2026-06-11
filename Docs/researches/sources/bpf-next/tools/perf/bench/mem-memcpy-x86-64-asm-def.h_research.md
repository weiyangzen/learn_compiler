# Research: sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm-def.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm-def.h`
- Purpose: enumerates the x86_64 memcpy assembly variants exposed to the benchmark framework.
- Important symbols/configuration: `memcpy_orig` (`x86-64-unrolled`) and `__memcpy` (`x86-64-movsq`) entries.
- Dependencies/integration/risks: consumed by both declarations and function-table generation; names/descriptions must track the underlying kernel assembly implementations.
