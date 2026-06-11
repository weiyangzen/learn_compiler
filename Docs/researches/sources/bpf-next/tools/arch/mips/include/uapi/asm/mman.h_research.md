# Research: sources/bpf-next/tools/arch/mips/include/uapi/asm/mman.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/mman.h`
- Purpose: standalone MIPS memory-mapping/protection constant table for tools/perf, including fixes for missing advices/flags.
- Important symbols and deps: explicit `MADV_*`, `MAP_*`, and `PROT_*` values, plus zeroed compatibility definitions for `MADV_SOFT_OFFLINE`, `MAP_32BIT`, `MAP_UNINITIALIZED`.
- Integration/risk/study notes: unlike most other arch shims, this does not include the generic header and instead spells out constants. That makes drift risk higher if kernel UAPI values change.
