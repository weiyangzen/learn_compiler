# Research: sources/bpf-next/tools/arch/parisc/include/uapi/asm/mman.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/mman.h`
- Purpose: parisc memory-mapping constant shim for tools/perf.
- Important symbols and deps: explicit `MADV_*`, `MAP_*`, `PROT_*` values and compatibility zeroes for `MAP_32BIT`/`MAP_UNINITIALIZED`.
- Integration/risk/study notes: like MIPS, values are locally duplicated rather than imported from generic headers, which increases maintenance drift risk.
