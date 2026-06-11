# Research: sources/bpf-next/tools/perf/bench/mem-memcpy-arch.h

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/mem-memcpy-arch.h`
- Purpose: declares architecture-specific memcpy benchmark entrypoints when x86_64 support is enabled.
- Important symbols/configuration: `MEMCPY_FN` macro expansion against `mem-memcpy-x86-64-asm-def.h`.
- Dependencies/integration/risks: purely a declaration bridge; correctness depends on the def file and assembly wrapper exporting matching symbol names/signatures.
