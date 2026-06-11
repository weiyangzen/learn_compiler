# Research: sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm.S

Source group: `group-004439-bf0f10ccb37b`
Grouped report: `Docs/researches/groups/group-004439-bf0f10ccb37b_research.md`

## `sources/bpf-next/tools/perf/bench/mem-memcpy-x86-64-asm.S`
- Purpose: user-space wrapper that repackages kernel `arch/x86/lib/memcpy_64.S` for the perf bench build.
- Important symbols/configuration: macro overrides for symbol visibility and exception-table helpers, `#define memcpy MEMCPY`, include of kernel assembly, and explicit `.note.GNU-stack`.
- Dependencies/integration/risks: binary-tooling relevant file; wrapper assumptions about kernel assembly macros are brittle, so upstream assembly changes can break user-space inclusion.
