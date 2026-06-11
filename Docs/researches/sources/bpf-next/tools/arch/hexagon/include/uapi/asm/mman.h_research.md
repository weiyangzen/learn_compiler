# Research: sources/bpf-next/tools/arch/hexagon/include/uapi/asm/mman.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/hexagon/include/uapi/asm/mman.h`
- Purpose: Hexagon mmap compatibility shim for tools/perf.
- Important symbols and deps: includes generic mman header and defines missing `MAP_32BIT` as `0`.
- Integration/risk/study notes: compile-time portability aid only; no architectural semantics are implemented.
